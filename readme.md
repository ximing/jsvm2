# JSVM2

![build workflow](https://github.com/ximing/jsvm2/actions/workflows/build.yml/badge.svg)
[![Coverage Status](https://coveralls.io/repos/github/ximing/jsvm2/badge.svg?branch=master)](https://coveralls.io/github/ximing/jsvm2?branch=master)
![NPM](https://img.shields.io/npm/l/jsvm2?style=flat-square)
![npm bundle size](https://img.shields.io/bundlephobia/min/jsvm2?style=flat-square)

用 TypeScript 实现的 JavaScript 解释器。可以从函数和闭包入手，看看解释器如何找到一个变量所属的作用域。

**[打开交互示例](https://ximing.github.io/jsvm2/playground)** · [项目文档](https://ximing.github.io/jsvm2/) · [实现笔记](https://ximing.ren/works/jsvm2/)

选「函数和闭包」并运行。第一个计数器从 0 开始，读到 1 和 2。第二个从 10 开始，读到 11 和 12。切回第一个，下一次读到的还是 3。再改其中一个初始值试试。

网页使用[简化的浏览器实现](docs/src/utils/jsvm2-browser.ts)，请只运行自己信任的代码。要验证 npm 包的行为，请参照[解释器测试](./__tests__/helper.ts)。想看同一类程序编译成的字节码，可以试试 [JSVM3](https://ximing.github.io/jsvm3/)。

## Specification

https://www.ecma-international.org/wp-content/uploads/ECMA-262_5th_edition_december_2009.pdf

## 使用方法
```bash
npm i -S jsvm2
```
参考 [__tests__/helper.ts](__tests__/helper.ts)

## 语法支持情况

注：引擎表现为严格模式

### ES5

- [x] File
- [x] Program
- [x] Identifier
- [x] NullLiteral
- [x] StringLiteral
- [x] NumericLiteral
- [x] BooleanLiteral
- [x] RegExpLiteral
- [x] VariableDeclaration
- [x] FunctionDeclaration
- [x] FunctionExpression
- [x] ArrayExpression
- [x] VariableDeclarator
- [x] ExpressionStatement
- [x] BlockStatement
- [x] ConditionalExpression
- [x] EmptyStatement
- [x] DebuggerStatement
- [ ] WithStatement: t.WithStatement; // 不实现，@babel/parse 在严格模式下禁用 WithStatement
- [x] ReturnStatement
- [x] LabeledStatement
- [x] BreakStatement
- [x] ContinueStatement
- [x] IfStatement
- [x] SwitchStatement
- [x] SwitchCase
- [x] ThrowStatement
- [x] TryStatement
- [x] CatchClause
- [x] ForStatement
- [x] WhileStatement
- [x] DoWhileStatement
- [x] ForInStatement
- [x] ThisExpression
- [x] ObjectExpression
- [x] ObjectProperty
- [x] ObjectMethod
- [x] UnaryExpression
- [x] UpdateExpression
- [x] BinaryExpression
- [x] AssignmentExpression
- [x] LogicalExpression
- [x] MemberExpression
- [x] CallExpression
- [x] NewExpression
- [x] SequenceExpression

### ES2015

- [x] VariableDeclaration (let/const)
- [x] ArrowFunctionExpression
- [ ] TemplateLiteral
- [ ] TaggedTemplateExpression
- [x] ForOfStatement
- [ ] ClassDeclaration
- [ ] ClassExpression
- [ ] ClassBody
- [ ] ClassMethod
- [x] MetaProperty
- [ ] Super
- [ ] TemplateElement
- [x] SpreadElement
- [ ] YieldExpression
- [x] ObjectPattern
- [ ] ArrayPattern
- [x] RestElement
- [x] AssignmentPattern
- [ ] ImportDeclaration
- [ ] ExportNamedDeclaration
- [ ] ExportDefaultDeclaration

### ES2016

- [x] BinaryExpression

### ES2017

- [ ] AwaitExpression

### Experimental

- [ ] ImportSpecifier
- [ ] ImportDefaultSpecifier
- [ ] ExportSpecifier
- [ ] SpreadProperty
- [ ] DoExpression
- [ ]Decorator

## Test
- [es5-testsuite](https://github.com/kangax/es5-testsuite)
- [ECMAScript Test262](http://test262.ecmascript.org/)
- JS 面试题
- 高程内 CASE
