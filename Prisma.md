### Initialize Prisma in your project
This command sets up Prisma in your project by creating a `prisma` directory with a `schema.prisma` file.
```sh
npx prisma init
```

### Generate Prisma Client
After defining your data model in the `schema.prisma` file, use this command to generate the Prisma Client
```sh
npx prisma generate
```

### Migrate Database

#### Create a new migration:
Creates a new migration file based on the changes in your `schema.prisma` and applies it to your database.
```sh
npx prisma migrate dev --name migration_name
```

#### Apply pending migrations
Applies all pending migrations to the database.
```sh
npx prisma migrate deploy
```

### Introspect Database
Updates your `schema.prisma` file to reflect the current state of your database schema.
```sh
npx prisma db pull
```

### Seed Database
Executes the seeding script to populate your database with initial data.
```sh
npx prisma db seed
```

### Open Prisma Studio:
Opens Prisma Studio, a GUI for viewing and editing data in your database.
```sh
npx prisma studio
```