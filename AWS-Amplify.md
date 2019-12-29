# How to add AWS Amplify to Starter-React-Flux

## Install

Install two Amplify clients.

```
npm install --save aws-amplify aws-amplify-react
```

Install `style-loader` abd `css-loader` for UI components of AWS Amplify.

```
npm install --save-dev style-loader css-loader 
```


## Configure

Update `webpack.common.js` as follows.

Add `.mjs"` **in front of** `extentions` section.

```
    extensions: [".mjs", ".ts", ".tsx", ".js", ".jsx"] //`.mjs` should be placed top in the array
```

Add configuration of `style-loader`, `css-loader`.

```
  module: {
    rules: [
      {
        test: /.(ts|tsx|js|jsx)$/,
        exclude: [path.resolve(__dirname, "node_modules")],
        loader: "babel-loader"
      },
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"] //Please use this order.
      }
    ]
  },
```

## For AWS AppSync (GraphQL)

- Currently `amplify-cli` has a bug of the GraphQL code generation. Please rename the directory `app` with `src` and related configuration of `package.json` and `webpack.common.js`.