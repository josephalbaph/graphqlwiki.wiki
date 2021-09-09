# GraphQL Code Generator Installation
[GraphQL Code Generator](https://www.graphql-code-generator.com/docs/getting-started/index)
## What is GraphQL Code Generator?
GraphQL Code Generator is a CLI tool that can generate TypeScript typings out of a GraphQL schema.
## Installation
### Install the basic GraphQL package
* `yarn add graphql`
* `npm install --save graphql`
### Install GraphQL Code Generator
* `yarn add -D @graphql-codegen/cli`
* `npm install --save-dev @graphql-codegen/cli`

_Avoid installing graphql, @graphql-codegen/cli and its plugins as global dependencies. This will cause issues because of duplications of the graphql package._

_Monorepo setup (e.g. Lerna, Yarn Workspaces), GraphQL Codegen uses require to load plugins and file. This might break and fail in case of hoisting._

## Initialization Wizard
* `yarn graphql-codegen init`
* `npx graphql-codegen init`
## Setup
### Install Typescript plugin
* `yarn add -D @graphql-codegen/typescript`
* `npm install --save-dev @graphql-codegen/typescript`
### Add the code generation script to package.json:
`{  "scripts": {    "generate": "graphql-codegen"  }}`

## Run the codegen
_GraphQL Code Generator looks for codegen.yml and codegen.json files by default._

```
schema: http://localhost:3000/graphql
generates:
  ./src/types.d.ts:
    plugins:
      - typescript
```
### Generate codegen
* `yarn generate`
* `npm run generate`