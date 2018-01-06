
Posse e concessão:
* A referência de posse é o direito de transferência: seu detentor é quem pode, em geral, conceder os demais direitos.
* Os direitos de uso e usufruto por exemplo, se exercidos isoladamente, por pessoa distinta daquele que tem o direito de posse, são direitos que foram concedidos em algum momento. Em casos raros, pode ter origem num desmembramento, o dono que guarda para si o usufruto mas transfere inclusive o direito de transferência para outro. 


## Direitos de propriedade

Mais simples
```
[<<Kind>>;Coisa]1..*--0..*[<<Relator>>;Posse]
[<<Kind>>;Pessoa]1..* --0..*[<<Relator>>;Posse]
```

Mais correto
```
[<<Kind>>;Coisa]1..*--0..4[<<Relator>>;Dirieto de propriedade]
[<<Kind>>;Pessoa]1..* --0..*[<<Relator>>;Dirieto de propriedade]

[<<Relator>>;Dirieto de propriedade]^[Uso]
[<<Relator>>;Dirieto de propriedade]^[Abuso]
[<<Relator>>;Dirieto de propriedade]^[Usufruto]
[<<Relator>>;Dirieto de propriedade]^[Transferência]
```

