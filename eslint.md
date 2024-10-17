 * custome rule
https://ronvalstar.nl/custom-local-eslint-rules

npm i -D file:eslint.overrides
```
module.exports = {
  create(context) {
    return {
      TSEnumDeclaration(node) {
        if (!node.const) {
          context.report({
            node,
            message: 'Use const enum instead of enum',
          });
        }
      },
    };
  },
};
```