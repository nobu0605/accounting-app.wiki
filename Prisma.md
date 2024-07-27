If using Prisma with Supabase, I had to write like this.

shema.prisma 
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
  directUrl = env("DIRECT_URL")
}

.env
DATABASE_URL=
DIRECT_URL=

https://supabase.com/partners/integrations/prisma