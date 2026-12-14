---
description: Get the Hibernate SessionFactory for a datasource
---

# ORMGetSessionFactory

Retrieve the Hibernate SessionFactory configured for this datasource or default datasource.

{% hint style="info" %}
The returned SessionFactory is a wrapper that knows about BoxLang entities. You can pass BoxLang entity names and instances to its Hibernate API, such as `getCache()` and `getMetamodel()`. The API is Hibernate 7, not Hibernate 5.

A call on an entity the session does not hold still throws `org.hibernate.TransientObjectException`, as Hibernate 5 did, so existing code that checks for new entities keeps working.
{% endhint %}

Hibernate 6 removed `SessionFactory.getClassMetadata()`. The wrapper still answers it, so code written for Hibernate 5 (cborm 5, mementifier) keeps working. See [Entity Metadata](#entity-metadata).

## Method Signature

```
ORMGetSessionFactory(datasource=[String])
```

### Arguments


| Argument     | Type     | Required | Description                                                                                                                    | Default |
| ------------ | -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------ | ------- |
| `datasource` | `String` | `false`  | The name of the datasource to retrieve the SessionFactory for. If not specified, the Application's default datasource is used. |         |

## Examples

Omitting a datasource name will return the default session factory:

```java
factory = ormGetSessionFactory();
```

Pass a datasource name when working with alternate datasources within the ORM app:

```java
factory = ormGetSessionFactory( "admin" );
```

## Entity Metadata

Hibernate 5 had `getClassMetadata( entityName )` and `getAllClassMetadata()` on the session factory. Hibernate 6 removed them, but the factory you get from `ormGetSessionFactory()` still has both, so existing calls work unchanged:

```java
factory = ormGetSessionFactory();

meta = factory.getClassMetadata( "Author" );
meta.getEntityName();             // "Author"
meta.getIdentifierPropertyName(); // "authorID"
meta.getPropertyNames();          // [ "firstName", "lastName", ... ]
meta.getPropertyType( "email" );

// Every entity, keyed by entity name
factory.getAllClassMetadata();
```

* The call is case insensitive: `getClassMetaData()` works too.
* It takes a BoxLang entity name.
* It returns `null` for a name that is not an entity, as Hibernate 5 did.
* The result is the entity's Hibernate 7 `EntityPersister`. It has the Hibernate 5 `ClassMetadata` methods, such as `getPropertyNames()`, `getPropertyTypes()`, `getPropertyType()`, `hasIdentifierProperty()`, `getIdentifierPropertyName()`, `getIdentifierType()` and `getEntityName()`.

The property types are Hibernate 7 classes. A collection is a `BagType`, a many-to-one is a `ManyToOneType`, but a basic column is no longer a class such as `BinaryType` or `StringType`. Code that decides by the type's class name needs a check for that.

New code should use `getMappingMetamodel().getEntityDescriptor( name )`, which returns the same persister. For a BoxLang struct of an entity's metadata, use [EntityGetMetadata](entitygetmetadata.md).

## Related

* [EntityCriteria](entitycriteria.md)
* [EntityDelete](entitydelete.md)
* [EntityEvict](entityevict.md)
* [EntityGetDatasource](entitygetdatasource.md)
* [EntityGetDirtyProperties](entitygetdirtyproperties.md)
* [EntityGetId](entitygetid.md)
* [EntityGetMetadata](entitygetmetadata.md)
* [EntityGetName](entitygetname.md)
* [EntityGetReference](entitygetreference.md)
* [EntityIsAttached](entityisattached.md)
* [EntityIsDirty](entityisdirty.md)
* [EntityLoad](entityload.md)
* [EntityLoadAsStruct](entityloadasstruct.md)
* [EntityLoadByExample](entityloadbyexample.md)
* [EntityLoadByPK](entityloadbypk.md)
* [EntityLoadByPKOrFail](entityloadbypkorfail.md)
* [EntityLoadOrFail](entityloadorfail.md)
* [EntityLoadOrNew](entityloadornew.md)
* [EntityLoadOrSave](entityloadorsave.md)
* [EntityLoadReadOnly](entityloadreadonly.md)
* [EntityLock](entitylock.md)
* [EntityMerge](entitymerge.md)
* [EntityNameArray](entitynamearray.md)
* [EntityNameList](entitynamelist.md)
* [EntityNew](entitynew.md)
* [EntityReload](entityreload.md)
* [EntitySave](entitysave.md)
* [EntityToQuery](entitytoquery.md)
* [EntityToStruct](entitytostruct.md)
* [ORMClearSession](ormclearsession.md)
* [ORMCloseAllSessions](ormcloseallsessions.md)
* [ORMCloseSession](ormclosesession.md)
* [ORMDiagnostics](ormdiagnostics.md)
* [ORMEvictCollection](ormevictcollection.md)
* [ORMEvictEntity](ormevictentity.md)
* [ORMEvictQueries](ormevictqueries.md)
* [ORMExecuteQuery](ormexecutequery.md)
* [ORMFlush](ormflush.md)
* [ORMFlushAll](ormflushall.md)
* [ORMGetHibernateVersion](ormgethibernateversion.md)
* [ORMGetSQLFunctions](ormgetsqlfunctions.md)
* [ORMGetSession](ormgetsession.md)
* [ORMGetSessionStatistics](ormgetsessionstatistics.md)
* [ORMIsSessionDirty](ormissessiondirty.md)
* [ORMReadOnly](ormreadonly.md)
* [ORMReload](ormreload.md)
