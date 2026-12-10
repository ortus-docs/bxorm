---
description: bx-orm 2.1.0 release notes, with what's new, improvements and bug fixes
icon: wand-magic-sparkles
---

# v2.1.0

Released 2026-12-10.

bx-orm 2.1.0 adds time-ordered UUID version 7 ids and fixes three bugs. There are no breaking changes: update the module and your code keeps working.

```bash
box install bx-orm@2.1.0
```

## What's New

### UUID Version 7 Ids


Set `generator="uuid7"` on an id to get a UUID version 7 ([RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)) when the entity is first saved:

```js
class persistent="true" table="orders" {

    @fieldtype( "id" )
    @generator( "uuid7" )
    @length( 36 )
    property id;

    property total;
}
```

```js
order = entityNew( "Order", { total : 99 } );
entitySave( order );
order.getId(); // "019ad3c4-7b2e-7c41-9f3a-5e8d2b6a1c07"
```

The id is a 36-character lowercase string with hyphens. Its first 48 bits are the time in milliseconds, so:

* **Ids sort by age.** Each id is greater than the one before it, even within the same millisecond, so `ORDER BY id` lists rows in the order they were created.
* **Indexes stay compact.** New rows go at the end of the primary-key index instead of at random places, as random UUIDs do, which keeps large tables fast to insert into.
* **It is a standard UUID.** Databases, `UUID.fromString()` and other systems read it as a version 7 UUID.

The existing `uuid`, `uuid2` and `guid` generators are unchanged. See [UUID Version 7 Generator](../modeling/identifiers.md#uuid-version-7-generator).

## Improvements

This release has no other behavior changes.

## Bug Fixes

* [BLMODULES-334](https://ortussolutions.atlassian.net/browse/BLMODULES-334) `entityLoad()` with a filter struct, its `sortOrder`, and `entityLoadByExample()` failed with `Could not resolve attribute` for properties named in PascalCase (`entityLoad( "Blog", { BlogName : "Gregory's Blog" } )`, `"BlogName desc"`). Property names are now matched to the entity's properties ignoring case, as in hand-written HQL.
* [BLMODULES-337](https://ortussolutions.atlassian.net/browse/BLMODULES-337) The `maxResults` and `offset` options of `ormExecuteQuery()`, `entityLoad()` and `dbtype="hql"` queries (`ormoptions`) failed with a `ClassCastException` for any value that was not a Java integer: a computed BoxLang number (`9*1`) or a numeric string (`"10"`). They now accept any value that casts to an integer.
* [BLMODULES-338](https://ortussolutions.atlassian.net/browse/BLMODULES-338) With no `dialect` set, an application on MariaDB through the MySQL driver (bx-mysql) failed to start: the driver reads a MySQL-only column while Hibernate detects the database (`Unknown column 'RESERVED'`). When the MySQL driver reports a MariaDB server, or the driver cannot list the database's reserved words, the ORM now reads the database name and version from the connection and tells Hibernate, which then picks the matching dialect (MariaDB). Other databases are still detected by Hibernate. Setting `dialect` skips the check.

## Good to Know

Hibernate 7 checks the types in every HQL comparison, so `where p.released = 1` (a boolean compared with an integer) and `where p.blog = 5` (a to-one relationship compared with an id literal) fail with `orm.query.semantic`. Bind the value as a parameter instead: `where p.released = :released` with `{ released : true }`. See [Test Your HQL and Raw Hibernate Code](upgrading-to-2.0.0.md#11-test-your-hql-and-raw-hibernate-code).
