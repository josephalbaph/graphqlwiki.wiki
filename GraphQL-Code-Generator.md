# GraphQL Code Generator
[GraphQL Code Generator](https://www.graphql-code-generator.com/docs/getting-started/index)
## What is GraphQL Code Generator?
GraphQL Code Generator is a CLI tool that can generate TypeScript typings out of a GraphQL schema.
Installation
Installing Codegen#

First we need to make sure that the basic GraphQL package is within our dependencies, since GraphQL Code Generator depends on it:
With yarn

yarn add graphql
With npm

npm install --save graphql

Then we can install GraphQL Code Generator using yarn (or npm):
With yarn

yarn add -D @graphql-codegen/cli
With npm

npm install --save-dev @graphql-codegen/cli
Global Installation

Please avoid installing graphql, @graphql-codegen/cli and its plugins as global dependencies. This will cause issues because of duplications of the graphql package. Install it only locally in your project.
Monorepo

If you are using Monorepo setup (Lerna/Yarn Workspaces/anything else), please note that GraphQL Codegen is using require to load plugins and file. This might break and fail in case of hoisting.

If you are having issues with loading GraphQL-Codegen plugins, make sure it's installed correctly, at the same level of node_modules, and make sure it's accessible and available for the Codegen CLI.
Initialization Wizard#

After installing those dependencies, GraphQL Code Generator lets you set up everything by simply running the following command:
With yarn

yarn graphql-codegen init
With npm

npx graphql-codegen init

Question by question, it will guide you through the whole process of setting up a schema, selecting and installing plugins, picking a destination to where your files are generated, and a lot more.

If you don't want to use the wizard, we've got you covered, just continue reading the next sections.
Setup#

GraphQL Code Generator's behavior is bound into plugins, thus we will need to install one of them, for example:
With yarn

yarn add -D @graphql-codegen/typescript
With npm

npm install --save-dev @graphql-codegen/typescript

Although this can be used directly, it's recommended to add the code generation script to your package.json:

{  "scripts": {    "generate": "graphql-codegen"  }}

This will simplify its usage, and you'll be able to run the codegen with the following command:
With yarn

yarn generate
With npm

npm run generate

GraphQL Code Generator looks for codegen.yml and codegen.json files by default. An example can be seen below:

schema: http://localhost:3000/graphqlgenerates:  ./src/types.d.ts:    plugins:      - typescript

Running the codegen#

By running the following command, the GraphQL schema will be fetched from the route endpoint and the typescript definitions will be generated in the specified destination:
With yarn

yarn generate
With npm

npm run generate