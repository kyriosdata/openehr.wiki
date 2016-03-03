Com o objetivo de serializar todas as classes do modelo de Referência do OpenEHR (v1.02), foi criado uma implementação alternativa para possibilitar essa serialização.

Para criar uma instância da implementação alternativa podemos utilizar a classe ``` MrFactory ```.

```java
Mr mr = new MrFactory().getMr();
```
## Adicionar uma classe
Adicionar uma instância da classe DV_STATE do modelo de referência.
```java
int index = mr.adicionaDvState(19875, false);
```
Observe que em todas as funções ```adicionar``` da classe ```Mr``` retornam um index, que é o identificador do objeto em relação a sua posição armazenada no vetor de bytes.

### Adicionando os atributos de uma classe.
Uma classe pode ser composta por tipos primitivos ou variáveis. Pensando nisso, essa abordagem, define que os tipos variáveis referenciáveis devem ser adicionados antes de inserir a classe que contém os respectivos atributos.
Como podemos ver no exemplo abaixo.
```java
int idDvCodedText = mr.adicionaDvCodedText(
                mr.adicionaDvUri("http://google.com.br"),
                mr.adicionaCodePhrase("centc251::nnnnnnn"),
                mr.adicionaCodePhrase("centc252::nnnnnnn"),
                mr.adicionaCodePhrase("centc253::nnnnnnn"),
                18, "a", "b"
        );

int index = mr.adicionaTermMapping(mr.adicionaCodePhrase("centc251::nnnnnnn"), '>', idDvCodedText);
```

O modelo trata como referência todos os atributos que não são de tipos primitivos. Como String, Objeto e List(Vetor).

Como podemos ver no exemplo anterior a classe ```TERM_MAPPING``` tem os atributos ```CODE_PHRASE```, ```char``` e um ```DV_CODED_TEXT```.
```java
int index = mr.adicionaTermMapping(mr.adicionaCodePhrase("centc251::nnnnnnn"), '>', idDvCodedText);
```
Portanto o devemos primeiro adicionar ```CODE_PHRASE``` e ```DV_CODED_TEXT``` e depois adicionar ```TERM_MAPPING```
