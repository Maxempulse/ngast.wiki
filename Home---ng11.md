Welcome to the ngast 11 wiki!
There had been a few breaking changes between Angular 10 and 11 regarding 2 classes which are treated within the 1st commit.
There may be typings problems that I got through modifying @angular/compiler-cli/src/ngtsc/reflection/src/host.d.ts around line 93 :
***************************
// ORIGINAL 
`export declare type ClassDeclaration<T extends DeclarationNode = DeclarationNode> = T & {`
    `name: ts.Identifier;`
 `};`
***********
// BUILDABLE AS IS
`export declare type ClassDeclaration<T extends DeclarationNode = DeclarationNode> = (ts.Declaration | ts.Expression) & {`
    `name: ts.Identifier;`
`}`
****************************
This should be managed another way.
