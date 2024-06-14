## Refactoring of service repo layers for migration from Neo4j to EdgeDB

Although the primary task here is to create new EdgeDB repos that are completely independent of the current Neo4J implementation, the path there is a bit tangled.  Therefore, in addition to creating sister `object.edgedb.repository.ts` files for each of our existing `object.repository.ts` files, there are also some steps needed to make those new repo files as clean as possible.  For example, there are certain Neo4j implementation details that are currently woven into the service layer and need to be moved into the current repo layer.  This page will attempt to list out the items in the existing service and repo layers that will need some attention as we create our new EdgeDB repo layer.

### Dto
* [ ] Any `ID`s which represent links need to be changed to `LinkTo`

### Service
* [ ] Secure
  * [ ] Remove `async`; the previous API was potentially fetching things from the DB, but the current API assumes it already has everything
  * [ ] The above will allow the unwrapping of all `Promise.all` calls throughout the entire service; remove the method doing this
* [ ] Reads
  * [ ] Should only be one repo call
* [ ] Creates
  * [ ] Should only be one repo call
  * [ ] Move constraints / checks to repo
  * [ ] Okay to leave `this.privileges(...)` calls for now
* [ ] Updates
  * [ ] Two repo calls (one read and one update; everything else should be moved to the repo)
  * [ ] `verifyChanges` and `getActualChanges` previously needed secure objects, but the new API doesn't need those
  * [ ] Switch from the `readOne` method in the service to the `readOne` method in the repo
* [ ] Deletes
  * [ ] Two repo calls
  * [ ] Switch from the `readOne` method in the service to the `readOne` method in the repo
  * [ ] Okay to leave `this.privileges(...)` calls for now
* [ ] Lists
  * [ ] Should only be one repo call
  * [ ] Remove any `mapListResults` methods
  * [ ] Move any "can read redacted" checks to the repo

### Repository
* [ ] Hydrate
  * [ ] Any `ID`s that were changed to `LinkTo`s in the dto need to have their reference adjusted here to be an object as well
    * Example `language: 'language.id'` -> `language: 'language { .id }'` 
* [ ] Updates
  * [ ] Adjust update input to accept `UnsecuredDto<Object>`
  * [ ] A final read call should be performed (and returned) after the update call (if the result is being used in the service)

### Examples
* [Field Region Queries](https://github.com/SeedCompany/cord-api-v3/pull/3052)
* [Location Queries](https://github.com/SeedCompany/cord-api-v3/pull/3074)
* [Variance Explanation Queries](https://github.com/SeedCompany/cord-api-v3/pull/3116)
* [Language Queries](https://github.com/SeedCompany/cord-api-v3/pull/3118)