[Código de exemplo desta página](https://github.com/dn32/dn32.infra.exemplos/tree/master/030-Servico)

O serviço é o processador das regras de negócio do sistema.

Cada controller, tem um serviço padrão vinculado por meio da herança de `DnController<T>` ou `DnControllerDeServico<TS>`. No primeiro caso, o serviço padrão é um `DnServico<T>`. No segundo caso, o serviço é o `TS` que deve ser um serviço customizado.

O vinculo entre o controller e o serviço é automático, portanto, todo controller pode a qualquer momento chamar seu serviço simplesmente mencionando o termo `Servico.xtpo`, onde *xpto* é  o método ou propriedade do serviço desejado.

Vamos avaliar alguns exemplos já mencionados anteriormente para um melhor detalhamento:
```Csharp
[Route("/api/[controller]/[action]")]
public class ClienteController : DnController<Cliente>
{
    [HttpPost]
    public async Task<Cliente> AdicionaRelatorioServicor([FromBody] Cliente cliente)
    {
        return await Servico.AdicionarAsync(cliente);
    }
}

public class Cliente : DnEntidade
{    
    [Key]
    public int Id { get; set; }

    public string Email { get; set; }

    public string Nome { get; set; }
}
```
No exemplo acima, Servico é um `DnServico<Cliente>`. Se isso não está claro, reinicie a leitura dessa página à partir do topo.

Quando criamos um serviço customizado para tratar operações da entidade acima:

```Csharp
public class ClienteServico : DnServico<Cliente>
{
    public override async Task<Cliente> AdicionarAsync(Cliente entidade)
    {
        await Validacao.AdicionarAsync(entidade);
        return await Repositorio.AdicionarAsync(entidade);
    }
}

```
Uma vez criado um serviço para `Cliente` (classe que herda de `DnServico<Cliente>`), este serviço assume o lugar do serviço genérico `Servico` em `ClienteController`. Isso se dá de forma automática. Portanto, quando um serviço customizado existir, esse automaticamente será o serviço padrão dessa entidade. Quando não existir, o serviço padrão é o serviço genérico para a entidade (`DnServico<Cliente>`).

-----

Os métodos presentes no serviço mencionado acima são métodos que já vem por padrão no `DnServico<Cliente>`. Veja todos os métodos em [DnServico\<T\>](DnServico). Quando um novo método é criado no serviço customizado, para que controller tenha acesso ao serviço customizado, fa-se necessário fazer um *cast* em `Servico`. Veja um exemplo de como fica:

```Csharp

public class ClienteController : DnController<Cliente>
{
    public new ClienteServico Servico => base.Servico as ClienteServico;

    [HttpPost]
    public async Task AdicionarCustomizado([FromBody] Cliente cliente)
    {
        await Servico.AdicionarCustomizado(cliente.Email, cliente.Nome);
    }
}

public class ClienteServico : DnServico<Cliente>
{
    public async Task AdicionarCustomizado(string email, string name)
    {
        var entidade = new Cliente
        {
            Email = email,
            Nome = name
        };

        await Validacao.AdicionarAsync(entidade);
        await Repositorio.AdicionarAsync(entidade);
    }
}
```
Veja como ficou: `public new ClienteServico Servico => base.Servico as ClienteServico;` agora está explicitamente indicando que o `Servico` é um `ClienteServico` e portanto tem acesso facilitado a todos os recursos do serviço customizado.

Não há impedimentos quanto a fazer *casts* como `Servico as ClienteServico` ou `(ClienteServico)Servico`. O exemplo acima é somente uma recomendação para facilitar o uso dos serviços customizados quando houver.

Com isso entendemos como acessar um serviço padrão ou customizado de uma entidade à partir do controller de uma entidade.

Vaja como ficou a hierarquia do serviço customizado:

`ClienteServico < DnServico<Cliente> < DnServicoTransacional < DnServicoBase`

---
Vamos avaliar uma segunda situação:
Um controller nem sempre tem uma entidade relacionada ao banco de dados. 

Como exemplo vamos citar um controller de relatórios que não tem relacionamento direto com qualquer entidade.

Para este caso, devemos criar um serviço customizado ao mesmo tempo que criarmos o controller, pois se o controller não tem entidade, não tem por que haver um serviço padrão (criado automaticamente) para ele. Vamos ao exemplo:

```Csharp
public class RelatorioController : DnControllerDeServico<RelatorioServico>
{
    public int ObterQuantidade()
    {
        return Servico.ObterQuantidade();
    }
}

public class RelatorioServico : DnServicoTransacional
{
    public int ObterQuantidade()
    {
        return 10;
    }
}
```
Note que esse controller herda de `DnControllerDeServico<RelatorioServico>` que já aponta para o serviço customizado, logo podemos entender que *Servico* será do tipo *RelatorioServico* que indicamos.

Então para acessarmos os métodos e propriedades desse serviço customizado, basta mencionarmos sem qualquer necessidade de cast: `Servico.ObterQuantidade()`.


Vaja a hierarquia do serviço customizado sem entidade:

`DnServicoTransacional < DnServicoBase`

Finalizamos aqui a explicação de como ter acesso a recursos de um serviço à partir de um controller, mas temos mais informações sobre serviços abaixo.

---


## Importante 1
**Não é permitida** a criação de mais que um serviço para um mesmo tipo de entidade. Por exemplo, não se pode criar algo como exemplo abaixo:

````Csharp
public class ClienteServico1 : DnServico<Cliente>{}
public class ClienteServico2 : DnServico<Cliente>{}
````
Cada entidade deve ter somente um servico.

## Importante 2
Há uma blindagem no contexto de um servico que faz com que ele não consiga ter acesso aos repositórios que não são pertinentes ao seu contexto próprio. Por exemplo: Um serviço de *Cliente* não consegue ter acesso a um repositório de *Usuário*, mas somente ao seu próprio repositório (Repositório de cliente). Para ter acesso ao repositório de usuários, o serviço de cliente deve acessar por meio de injeção de dependêncio ao serviço de usuário.
Essa é uma garantia do emprego de boas práticas.


#### Serviços dentro de serviços e Injeção de dependência
Note que um controller só consegue acessar ao serviço que lhe represente.
Logo se um serviço necessita ter acesso a dados de uma entidade que não representa, esse deve solicitar os dados ao serviço responsável pela entidade desejada.

Vamos entender como isso funciona com mais um exemplo:

```Csharp
public class RelatorioServico : DnServicoTransacional
{
    protected virtual ClienteServico ClienteServico => null;

    public int ObterQuantidade()
    {
        return ClienteServico.ObterQuantidade();
    }
}

public class ClienteServico : DnServico<Cliente>
{
    public int ObterQuantidade() => 10;
}
```
No exemplo acima, o serviço `RelatorioServico` obtém a quantidade de *Clientes* por meio do método `ObterQuantidade` que está no serviço de clientes.
Isso é possível por meio da propriedade  `protected virtual ClienteServico ClienteServico => null;` adicionada ao serviço `RelatorioServico`.

Como a propriedade é do tipo `ClienteServico `, fica fácil compreender por que é possível fazer a chamada ao serviço *ClienteServico*, o que não está claro nesse código é o momento em que a propriedade *ClienteServico* será instanciada. Compreenda isso na referência abaixo:

>**Referência:**
>Basta adicionar uma propriedade do tipo de serviço desejado, que tenha os modificadores *protected virtual* que esta estará instanciada quando necessitar utilizar por meio do padrão *Lazy loading*.
>Pontanto, toda e qualquer propriedade de dentro de um serviço que tenha como tipo um serviço padrão ou customizado, deve possuir os modificadores `protected virtual` e poderão ser acessadas a qualquer momento que a arquitetura cuidará de injetar as dependências em tempo de execução.
Caso o cliente não tivesse um serviço customizado, ou não fosse necessário acessar qualquer recurso customizado dele, o acesso ao serviço base dele seria pela depenência: `protected virtual DnServico<Cliente> DnServico<Cliente> => null;`

>
>Veja mais sobre o assunto em  [Injeção de dependências](injecao-de-dependencias).

---

Pra prosseguir, veja o item [DnServico](DnServico)
