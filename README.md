# react-admin-v0.1

**English** · [Türkçe](README.tr.md)

The first version of my React admin panel (2019): AdminLTE 3, Apollo Client hooks and product / stock management.

> **Status:** Archived. Prototype from 2019, kept for reference; no longer maintained.

I built the first version in July 2019 and added the login flow in December 2019. It is the earlier form of [react-admin](https://github.com/furkancelik/react-admin): the file layout, the token check in `Initializing.js` and the session wrapper that calls the `me` query carry over almost unchanged. The UI is in Turkish.

The screens manage products (name, stock code, barcode, stock, price, images). The GraphQL API behind them is not on GitHub.

## Features
- Login: the `login` mutation returns a JWT, which is kept in `localStorage` and sent in the `authorization` header; a session wrapper checks it with the `me` query and logs out when the check fails.
- Products: list with react-table (filters, paging, thumbnail), create, edit, detail, and delete with an optimistic cache update.
- Image picker modal: browse server folders, upload several files, create folders and delete files (`allFiles`, `fileUpload`, `newFolder`, `removeFiles`).
- Rich text field with CKEditor 4.
- AdminLTE 3 layout as React components, Font Awesome 5 icons and a 404 page.

## Tech stack
- React 16.8 (hooks), react-scripts 3.0.1
- apollo-boost 0.4, react-apollo 2.5, react-apollo-hooks 0.5, graphql 14
- AdminLTE 3.0, Bootstrap 4.3, jQuery 3.4
- react-table 6, ckeditor4-react 1.0, axios 0.19, lodash, react-router-dom 5

## Project structure
```text
src/
  index.js              # Apollo Client with the token header
  Initializing.js       # shows the login page or the router, depending on the token
  config.js             # API address, GET / POST / upload helpers
  store/queries.js      # GraphQL documents: products, me, login
  pages/
    Product/            # data / create / edit / detail + shared _form
    sessionWrapperHOC.js
  components/
    Layout/             # AdminLTE 3 header, sidebar, footer, card, login page
    FileEditor/         # image picker and file browser modal
```

## Running locally
```bash
yarn install
yarn start
```
In development the app calls `http://localhost:5000/graphql` and `http://localhost:5000/file-upload` (see `src/config.js`); the production address is a placeholder. The API is not included.

> Written for React 16.8 and Create React App 3 in 2019; it will likely need updates to run on current versions.

## Architecture family

From 2018 to 2020 I built websites on a GraphQL API + React admin panel architecture and kept reworking it. These repositories are the versions that ended up on GitHub:

| Year | Repository | Role | Key technology |
| --- | --- | --- | --- |
| 2018 | [cms](https://github.com/furkancelik/cms) | Admin panel (CMS start) | React 16, MobX 4, AdminLTE 2 |
| 2019 | [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate) | API boilerplate | Apollo Server (Express), Mongoose, bcrypt, JWT |
| 2019 | [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) | Admin panel | AdminLTE 3, Apollo Client hooks, JWT login |
| 2020 | [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader) | Experiment | MongoDB driver, DataLoader, N+1 query logging |
| 2020 | [gql-api](https://github.com/furkancelik/gql-api) | API | PostgreSQL, DataLoader, JWT, schema merging |
| 2020 | [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb) | API | Mongoose, DataLoader, JWT, file uploads |
| 2020 | [react-admin](https://github.com/furkancelik/react-admin) | Admin panel | Apollo Client, React Bootstrap, file manager |

`react-admin-v0.1` is the first admin panel built on Apollo Client and the direct ancestor of `react-admin`. Its login contract (`login(data: loginUserInput) { token }`, raw token in the `authorization` header) is the one from `graphql-boilerplate`, but the product API it was written for is not part of this family.
