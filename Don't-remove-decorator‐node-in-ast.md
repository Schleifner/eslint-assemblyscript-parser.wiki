# remove decorators by `return undefined` may not feasible
## Let's start with the conclusion to save your time.  

The definition of tstree is different from that of estree, presumably because estree is not very friendly to the syntax like `export function func(){} `  in versions of typescript after es5.  In estree, `export` in `export function...` is created as a new node, causing the `@lazy` decorator ~~previously deleted in modifier~~ to be restored, and the `@lazy node` is `re-synthesized`, `lexically analyzed` as a token, and ultimately put into the node of ast as an `identity`, whereas in typescript the `@lazy` decorator should stay in `trivia` and not in the `ast`, which means that `@lazy` will be correctly ignored and the rest of the code checking will be done smoothly. Overall, estree's incompatibility with the `export function` syntax leads to the error.
## Specifically
In the eslint-assemblyscript-parser project **`test branch`** [function override](https://github.com/Schleifner/eslint-assemblyscript-parser/blob/test/src/asParser.cjs), function `transformerFactory` tried to modify part of content before one tsTree converting to a esTree.  Specifically, `return  undefined` tried to remove decorators in tsTree that are related to assemblyscript-specific syntax to make typescript-parser support assemblyscript.  In the `astconverter` function of @typescript-eslint/parser, add a layer of processing to ast during tsTree passing to esTree.  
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
For example, like the following piece of code, esTree wants to ignore `@lazy` like ts does, so that the code checking process afterward will not be impacted.
```typescript  
@lazy export function lazyFuncUsed(): void {}
```  
Put this code in [astexplorer](https://astexplorer.net/) and then, the astexplorer will report an error straight away. Choose options with `javascript` and `@typescript-eslint/parser`.  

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
But when the parent node checking in `function addSyntheticNodes` had been closed, the program will correctlly run.  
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
  
# Can not remove the decorator by changing `modifier-range` of node  
## By modifying range why doesn't work?

Modify array will have other modify and decorator cross appear, directly change the start and end of the range is obviously not right, although this situation does not know whether it will occur, but theoretically it is possible.  
### On the other hand,  
Parent and child nodes are overlapping in content, and changing the `RANGE` of only one node does not guarantee that the final result will be as expected; it is difficult to change every layer of nodes involved, and there may be other checks afterwards