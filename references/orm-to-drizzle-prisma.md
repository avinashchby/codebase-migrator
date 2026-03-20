# ORM to Drizzle/Prisma Migration Reference

## Why Migrate

Legacy ORMs (Sequelize, TypeORM, Mongoose for SQL-like usage, SQLAlchemy with heavy model coupling) often have poor TypeScript support, generate unpredictable queries, and couple business logic to the ORM's API. Drizzle and Prisma provide full type safety, predictable SQL generation, and better migration tooling.

**Choose Drizzle** when: you want SQL-like syntax, minimal abstraction, and zero code generation. Drizzle schemas are TypeScript files that double as type definitions. Queries read like SQL.

**Choose Prisma** when: you want a schema-first approach with a custom DSL, powerful migration system, and Prisma Studio for visual data browsing. The generated client provides excellent autocompletion.

## Coexistence Strategy: Repository Pattern

Never swap ORMs in-place. Introduce a repository abstraction layer that both ORMs can implement:

```typescript
// Define the interface
interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  create(data: CreateUserInput): Promise<User>;
  update(id: string, data: UpdateUserInput): Promise<User>;
  delete(id: string): Promise<void>;
}

// Old implementation (e.g., Sequelize)
class SequelizeUserRepository implements UserRepository {
  async findById(id: string) {
    const row = await UserModel.findByPk(id);
    return row ? mapToUser(row) : null;
  }
  // ... other methods
}

// New implementation (e.g., Drizzle)
class DrizzleUserRepository implements UserRepository {
  constructor(private db: DrizzleDB) {}
  async findById(id: string) {
    const rows = await this.db.select().from(users).where(eq(users.id, id));
    return rows[0] ?? null;
  }
  // ... other methods
}
```

Swap implementations one entity at a time. Both hit the same database. The application code does not change.

## Migration to Drizzle

### 1. Install

```bash
npm install drizzle-orm
npm install -D drizzle-kit
```

Plus the appropriate driver: `pg` (PostgreSQL), `mysql2` (MySQL), `better-sqlite3` (SQLite).

### 2. Define Schema

Translate existing ORM models to Drizzle schema files:

```typescript
// src/db/schema/users.ts
import { pgTable, text, timestamp, boolean } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: text('id').primaryKey(),
  email: text('email').notNull().unique(),
  name: text('name').notNull(),
  isActive: boolean('is_active').notNull().default(true),
  createdAt: timestamp('created_at').notNull().defaultNow(),
});

// Relations
import { relations } from 'drizzle-orm';
import { posts } from './posts';

export const usersRelations = relations(users, ({ many }) => ({
  posts: many(posts),
}));
```

### 3. Generate Migrations

```bash
npx drizzle-kit generate
```

Since the database already has tables (from the old ORM), mark existing migrations as applied or use `drizzle-kit push` for schema-only sync during development.

For production: generate the migration, then manually edit it to be a no-op for existing tables (or use `drizzle-kit introspect` to generate the schema from the existing database).

### 4. Query Translation

| Sequelize | Drizzle |
|-----------|---------|
| `User.findAll({ where: { isActive: true } })` | `db.select().from(users).where(eq(users.isActive, true))` |
| `User.findByPk(id)` | `db.select().from(users).where(eq(users.id, id))` |
| `User.create({ name, email })` | `db.insert(users).values({ name, email }).returning()` |
| `User.update({ name }, { where: { id } })` | `db.update(users).set({ name }).where(eq(users.id, id)).returning()` |
| `User.destroy({ where: { id } })` | `db.delete(users).where(eq(users.id, id))` |
| `User.findAll({ include: [Post] })` | `db.query.users.findMany({ with: { posts: true } })` |

## Migration to Prisma

### 1. Install

```bash
npm install prisma @prisma/client
npx prisma init
```

### 2. Introspect Existing Database

```bash
npx prisma db pull
```

This generates `schema.prisma` from the existing database. Review and adjust:
- Rename models to match your TypeScript naming conventions.
- Add `@map` and `@@map` to preserve original table/column names:
  ```prisma
  model User {
    id        String   @id
    email     String   @unique
    isActive  Boolean  @default(true) @map("is_active")
    createdAt DateTime @default(now()) @map("created_at")

    posts Post[]

    @@map("users")
  }
  ```

### 3. Baseline Migration

Since the database already exists:

```bash
mkdir -p prisma/migrations/0_init
npx prisma migrate diff --from-empty --to-schema-datamodel prisma/schema.prisma --script > prisma/migrations/0_init/migration.sql
npx prisma migrate resolve --applied 0_init
```

This tells Prisma the initial migration is already applied.

### 4. Generate Client

```bash
npx prisma generate
```

### 5. Query Translation

| Sequelize | Prisma |
|-----------|--------|
| `User.findAll({ where: { isActive: true } })` | `prisma.user.findMany({ where: { isActive: true } })` |
| `User.findByPk(id)` | `prisma.user.findUnique({ where: { id } })` |
| `User.create({ name, email })` | `prisma.user.create({ data: { name, email } })` |
| `User.update({ name }, { where: { id } })` | `prisma.user.update({ where: { id }, data: { name } })` |
| `User.destroy({ where: { id } })` | `prisma.user.delete({ where: { id } })` |
| `User.findAll({ include: [Post] })` | `prisma.user.findMany({ include: { posts: true } })` |

## Schema Migration Safety

Both Drizzle and Prisma generate SQL migration files. Before applying:

1. **Review the generated SQL.** Look for `DROP TABLE`, `DROP COLUMN`, or `ALTER TABLE ... DROP`. These are destructive.
2. **Never drop columns in the same migration that adds replacements.** Use a three-phase approach:
   - Phase A: Add new column, backfill data from old column.
   - Phase B: Update application code to use new column.
   - Phase C: Drop old column (after verifying no code references it).
3. **Test migrations on a staging database** that mirrors production schema and has representative data volume.
4. **Always generate down-migrations** (rollback SQL). Drizzle does not auto-generate down migrations — write them manually. Prisma's `migrate` does not support down either — keep backup SQL.

## TypeORM-Specific Notes

TypeORM uses decorators for schema definition. The migration is similar to Sequelize but watch for:

- `@Entity()` classes with inheritance (`@TableInheritance`, `@ChildEntity`). Map these to separate tables or use Prisma's `@@map` / Drizzle's table definitions.
- `QueryBuilder` chains. These are the most complex to translate — each chain must become a Drizzle/Prisma query.
- Subscribers and listeners (`@BeforeInsert`, `@AfterUpdate`). Replace with application-level middleware or database triggers.
- `Repository.save()` which upserts. Replace with explicit `create` or `update` calls.

## Mongoose (MongoDB) to Prisma

Prisma supports MongoDB. Translate Mongoose schemas:

```typescript
// Mongoose
const userSchema = new Schema({
  email: { type: String, required: true, unique: true },
  profile: { name: String, avatar: String },
});

// Prisma
model User {
  id      String  @id @default(auto()) @map("_id") @db.ObjectId
  email   String  @unique
  profile Profile?
}

type Profile {
  name   String?
  avatar String?
}
```

Key differences: Prisma for MongoDB uses `@db.ObjectId` for IDs, embedded documents become `type` (not `model`), and `populate()` is replaced by `include`.

## Common Gotchas

- **Transaction APIs differ.** Sequelize: `sequelize.transaction(async (t) => { ... })`. Drizzle: `db.transaction(async (tx) => { ... })`. Prisma: `prisma.$transaction([...])` or interactive `prisma.$transaction(async (tx) => { ... })`.
- **Raw queries.** Both Drizzle (`db.execute(sql`...`)`) and Prisma (`prisma.$queryRaw`) support raw SQL. Use for complex queries that the ORM cannot express.
- **Connection pooling.** Sequelize manages its own pool. Drizzle uses the driver's pool directly. Prisma manages connections internally. Adjust pool sizes when switching.
- **Soft deletes.** If the old ORM had built-in soft delete support, implement it manually in Drizzle (add `deletedAt` column, use `.where(isNull(users.deletedAt))` everywhere) or use Prisma middleware.
