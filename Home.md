# Welcome to the eslint-assemblyscript-parser wiki!  
> typescript-eslint/parser   version: ^6.9.0  
> typescript   version: ^5.2.2  
>> tsTree : Abstract Syntax Tree(ast) in typescript  
>> asTree : Abstract Syntax Tree(ast) in assemblyscript
  
## Let's start with the conclusion to save your time.  

> The definition of tstree is different from that of estree, presumably because estree is not very friendly to the syntax like `export function func(){} `  in versions of typescript after es5.  In estree, `export` in `export function...` is created as a new node, causing the `@lazy` decorator ~~previously deleted in modifier~~ to be restored, and the `@lazy node` is `re-synthesized`, `lexically analyzed` as a token, and ultimately put into the node of ast as an `identity`, whereas in typescript the `@lazy` decorator should stay in `trivia` and not in the `ast`, which means that `@lazy` will be correctly ignored and the rest of the code checking will be done smoothly. Overall, estree's incompatibility with the `export function` syntax leads to the error.
## Specifically
In the eslint-assemblyscript-parser project **`test branch`** [function override](https://github.com/Schleifner/eslint-assemblyscript-parser/blob/test/src/asParser.cjs), I'm trying to modify part of content between one tsTree converting to a esTree.  Specifically, I'm trying to remove decorators in tsTree that are related to assemblyscript-specific syntax to make typescript-parser support assemblyscript.  In the `astconverter` function of @typescript-eslint/parser, add a layer of processing to ast during tsTree passing to esTree.  
```javascript
// node_modules/@typescript-eslint/typescript-estree/dist/ast-converter.js
const transformerFactory = (context) => {
  return (rootNode) => {
      function visit(node) {
          node = ts.visitEachChild(node, visit, context);
          if (ts.isDecorator(node)) {
              return  undefined;
          } else {
              return node;
          }
      }
      return ts.visitNode(rootNode, visit);
  };
};
```
For example, like the following piece of code, I'd like esTree to ignore `@lazy` like ts does, so that the code checking process afterward will not be impacted.
```typescript  
@lazy export function lazyFuncUsed(): void {}
```  
Put this code in [astexplorer](https://astexplorer.net/) and you can see that it will report an error straight away. Choose options with `javascript` and `@typescript-eslint/parser`.  

> Parsing error: You can only use decorators on an export when exporting a class  
```javascript
function convertNode(node, parent) {
   ...
   case SyntaxKind.FunctionDeclaration:
      ...
      return this.fixExports(node, result);
   ...
}
```
```javascript
function addSyntheticNodes(nodes, pos, end, parent2) {
  scanner.resetTokenState(pos);
  while (pos < end) {
    const token = scanner.scan();
    const textPos = scanner.getTokenEnd();
    if (textPos <= end) {
      if (token === 80 /* Identifier */) {
        if (hasTabstop(parent2)) {
          continue;
        }
        Debug.fail(`Did not expect ${Debug.formatSyntaxKind(parent2.kind)} to have an Identifier in its trivia`);
      }
      nodes.push(createNode(token, pos, textPos, parent2));
...
```
After `if (token === 80) if (hasTabstop(parent2))`, `Debug.fail` will running, which means `functionDeclaration` node does not expect identifier `lazy`.  
But when i close the parent node checking, it will correctlly run.  
```javascript
function addSyntheticNodes(nodes, pos, end, parent2) {  
    scanner.resetTokenState(pos);  
    while (pos < end) {  
      const token = scanner.scan();  
      const textPos = scanner.getTokenEnd();  
      if (textPos <= end) {  
        if (token === 80 /* Identifier */) {  
          // if (hasTabstop(parent2)) {  
          //   continue;  
          // }  
          continue;  
          Debug.fail(`Did not expect ${Debug.formatSyntaxKind(parent2.kind)} to have an Identifier in its trivia`);  
        }  
        nodes.push(createNode(token, pos, textPos, parent2));  
      }  
... 
```
All in all, without `export`  
->> there would be no call to add a new node specific to the `estree`.  
->> There would be no call to `addSyntheticNodes`  
->> and no new node would be generated for `@lazy`, which is previos legal as trivia in tsTree.  