Com o objetivo de serializar todas as classes do modelo de Referência do OpenEHR (v1.02), foi criado uma implementação alternativa para possibilitar essa serialização.

Para criar uma instância da implementação alternativa podemos utilizar a classe ``` MrFactory ```.

```java
Mr mr = new MrFactory().getMr();
```

Adicionar uma instância da classe DV_STATE do modelo de referência.
```java
int index = mr.adicionaDvBoolean(true);
```
Observe que em todas as funções de ```adicionar``` na classe de Mr retorna um index, que é a referência do objeto em relação a sua posição armazenada no vetor de bytes.



