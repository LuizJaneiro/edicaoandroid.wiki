# Guia de desenvolvimento Android
 
Esse guia de estilo é um produto da nossa equipe de desenvolvimento Android. Reflete regras de programação da linguagem
Java que observamos ser eficientes no desenvolvimento de nossos projetos de aplicativos.

As diretrizes que aqui serão apresentadas encorajam práticas que buscam atingir as seguintes metas:

* Fazer com que seja mais difícil escrever erros de programação, ou então facilitar a busca e correção de erros.
* Melhorar a organização tanto para facilitar a leitura quanto melhorar a clareza do conteúdo. Tendo em vista que um mesmo projeto pode ser desenvolvido por mais de uma pessoa e também pode ser revisado por outra pessoa.

Alguns dos padrões que aqui podem ser observados podem opor os padrões seguidos pela comunidade Android, porém ressaltamos que testamos e utilizamos essas práticas em nossa equipe e as mesmas se mostraram serem mais eficientes até o presente momento.

Esse guia de estilo foi feito com base no que encontramos de mais relevante em guias de estilo utilizados no mercado em conjunto com a experiência da nossa equipe.

Dito isso, esse é um documento que será atualizado constantemente, a medida que nossa equipe e a linguagem Java evoluam, nossas práticas irão se adaptar acompanhando essas mudanças. Esse guia foi atualizado pela última vez em _ de _ de 2017.

 
## 1. Formatação de código
 
**1.1.** Use 4 espaços para tabs. Configure-os da seguinte forma: 
 
[FOTO ANDROID STUDIO]

**1.2.** Utilizar o comando de indentação do Android Studio, e não alterar nada depois. O comando pode ser feito com o atalho *control + alt + l* no Windows, *control + shift + alt + l* no Linux e *option + command + l* no Mac.

**1.3.** A abertura de chaves deve seguir na mesma linha da Classe, método, função e etc.
```java
//Certo
class UseClass{
    private void useMethod(){
        if(x == y){
            //codigo
        }
    }
}

//Errado
class UseClass
{
    func useMethod()
    {
        if (x == y)
        {
            //codigo
        }
    }
```
 
## 2. Nomenclatura
 
**2.1.** Usar camelCase para funções, métodos, variáveis, argumentos. 
 
**2.2.** Utilizar upperCamelCase para os nomes das classes. Para as *activities* e *fragments* utilizar o padrão 
*nomeActivity* ou *nomeFragment*.
 
**2.3.** Para os layouts, utilizar o padrão *nomedaclasse_tipo_funcao* para os *ids* de todas as *views*.
 
**2.4.** Definir os nomes dos drawables da seguinte forma:
 
**2.5.** Para outros casos como, por exemplo, *SharedPreferences* e *Bundle*, utilizar o seguinte padrão:
 
## 3. Estilo de Código
 
### 3.1. Geral
 
**3.1.1** Evitar criar variáveis globais a não ser que seja estritamente necessário.
 
**3.1.2** Utilizar ao máximo as funções já existentes do Java. Não há necessidade de se escrever código de ordenação, por exemplo. 
 
**3.1.3** Quebrar as linhas quando o conteúdo for muito grande.
 
**3.1.4** 
 
**3.1.5**
 
```java
public class HelloWorld
{
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```
 

