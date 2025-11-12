Due to the old difficult to produce and broken to use documentation system, this branch adds a new one using Swagger but with a different approach.

Now, the documentation folder has each module that wraps every endpoint of the API.
For example, the module "users" is representated by the folder "users" in the `src/documentation/` folder.

Inside every module documentation folder, there is a `paths` folder, a `schemas` folder, and the `index.ts` file:

-Paths folder: Here is where we place every path, with a TypeScript object structure instead of the old YAML. This is easier to write, because we have autocomplete thanks to the TypeScript types.

-Schemas folder: Here is where we place schemas related to the module. All schemas must end with the word "Schema" to differentiate them of the real dtos objects. For example, the schema that represents the DTO to create a user must be called `CreateUserInDtoSchema` instead of `CreateUserInDto`.

-index.ts file: Here is where we import all the paths and schemas of the module, to be later used by the `src/documentation/index.ts` file, which is imported in the `src/configuration/documentation.configuration.ts` file to show the documentation. In this file, we use the mergePaths utility function to avoid problems with endpoints with the same key.

Also, in the root of the `src/documentation/` folder, there is an schemas folder which includes the SuccesfulResponse and FailureResponse, which are functions that retrieves and  
```typescript
{ 
  error: <ERROR>, 
  timestamp: <TIMESTAMP>
} 
``` 
and 

```typescript
{ 
  value: <VALUE>, 
  timestamp: <TIMESTAMP>
}
``` 
documentation schemas.