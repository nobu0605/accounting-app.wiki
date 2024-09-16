## with Supabase
If using Prisma with Supabase, I had to write like this.<br>
<br>

shema.prisma <br>
datasource db {<br>
  provider = "postgresql"<br>
  url      = env("DATABASE_URL")<br>
  directUrl = env("DIRECT_URL")<br>
}<br>
<br>
.env<br>
DATABASE_URL=<br>
DIRECT_URL=<br>
<br>
https://supabase.com/partners/integrations/prisma

## prepared statement issue
https://github.com/prisma/prisma/issues/11643

## use enum in where clause
https://github.com/prisma/prisma/issues/14956

## Using variables
https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/raw-queries#using-variables