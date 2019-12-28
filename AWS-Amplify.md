# How to add AWS Amplify to Starter-React-Flux

## Install

Install two Amplify clients.

```
npm install --save aws-amplify aws-amplify-react
```

Install `css-loader` for authentication feature of `aws-amplify-react`.

```
npm install --save-dev css-loader 
```


## Configure

Update `webpack.common.js` as follows.


```
    extensions: [".mjs", ".ts", ".tsx", ".js", ".jsx"]
```
 
```
  module: {
    rules: [
      {
        test: /.(ts|tsx|js|jsx)$/,
        exclude: [path.resolve(__dirname, "node_modules")],
        loader: "babel-loader"
      },
      { // FROM THIS
        test: /\.css$/,
        use: ["css-loader"]
      } // TO THIS
    ]
  },
```