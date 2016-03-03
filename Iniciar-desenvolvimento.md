Com o objetivo de serializar todas as classes do modelo de Referência do OpenEHR (v1.02), foi criado uma implementação alternativa para possibilitar essa serialização.

Para criar a instância da implementação alternativa podemos utilizar a classe MrFactory.

```java
Mr mr = new MrFactory().getMr();
```

Adicionar classes