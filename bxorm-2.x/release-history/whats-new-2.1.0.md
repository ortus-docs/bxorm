---
description: What's new in bx-orm 2.1.0, time-ordered UUID version 7 ids
icon: wand-magic-sparkles
---

# What's New in 2.1.0

bx-orm 2.1.0 adds one feature: time-ordered UUID version 7 ids. There are no breaking changes. Update the module and your code keeps working.

```bash
box install bx-orm@2.1.0
```

## UUID Version 7 Ids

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
