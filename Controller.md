[Código de exemplo desta página](https://github.com/dn32/dn32.infra.exemplos/tree/master/020-Controller)

No padrão MVC, o controller é o ponto de entrada e saída de dados da aplicação para a API ou para o Browser.
Todo o fluxo de requisições obrigatoriamente dá início no controller.

Partindo desse princípio, vamos a alguns conceitos sobre o uso de controllers com a arquitetura:
#### Controllers que possuem relacionamento direto com entidade devem herdar diretamente de `DnController` ou superior.

Vaja a hierarquia:

`ClienteController < DnController<Cliente> < DnControllerDeServico < DnControllerBase < Controller`

A implementação fica da seguinte forma:
````Csharp
using dn32.infra;
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Threading.Tasks;

[Route("/api/[controller]/[action]")]
public class ClienteController : DnController<Cliente>
{
    [HttpPost]
    public async Task<Cliente> Adicionar([FromBody] Cliente cliente)
    {
        return await Servico.AdicionarAsync(cliente);
    }

    [HttpGet]
    public async Task<List<Cliente>> Listar()
    {
        var spec = CriarEspecificacao<DnTudoEspecificacao<Cliente>>();
        return await Servico.ListarAsync(spec);
    }
}

public class Cliente : DnEntidade
{
    [Key]
    public int Id { get; set; }

    public string Email { get; set; }

    public string Nome { get; set; }
}
````

Note que para invocar os métodos do serviço referente ao controller, deve-se fazer uso da propriedade **Servico** `Servico.AdicionarAsync(cliente)`.  É possível invocar vários métodos nativos de [DnServico](DnServico) que é o tipo de serviço padrão de `DnController<T>`.

Há um controller superior a DnController que pode ser utilizado para facilitar a criação de APIs. O controller **DnApiController** pode ser substituído pelo *DnController*, dessa forma, vários endpoints serão liberados por padrão, sem a necessidade de criar as Actions. Veja mais em [DnApiController](DnApiController)

O atributo *[DnDoc(EnumApresentar.Ocultar)]* pode ser utilizado sobre a classe do controller ou sobre uma Action para ocultar esse elemento da documentação do DnDoc. Veja mais em [DnDoc](DnDoc).

Para desativar uma action de um controle do qual está herdando, sobrescreva a Action e adicione o atributo *NonAction* conforme exemplo abaixo:

````Csharp
[DnDoc(EnumApresentar.Ocultar)]
public class ClienteController : DnApiController<Cliente>
{
    [NonAction] // Elimina a action do controller
    public override Task<DnResultadoPadrao<bool>> EliminarTudo([FromHeader] string APAGAR_TUDO = "false")
    {
        return base.EliminarTudo(APAGAR_TUDO);
    }
}
````

#### Controllers que **não** possuem relacionamento direto com entidade devem herdar diretamente de `DnControllerDeServico` e indicar um serviço para que o controlle chame para tratar as regras de negócio.

Vaja a hierarquia:

`RelatorioController < DnControllerDeServico<RelatorioServico> < BaseController`

`RelatorioController < DnControllerDeServico<RelatorioServico> < DnControllerBase < Controller`

A implementação fica da seguinte forma:
````Csharp
using dn32.infra;

public class RelatorioController : DnControllerDeServico<RelatorioServico>
{
    public int ObterQuantidade()
    {
        return Servico.ObterQuantidade();
    }
}
````

````Csharp
public class RelatorioServico : DnServicoTransacional
{
    public int ObterQuantidade()
    {
        return 10;
    }
}
````

Nos exemplos acima, apesar de ter um serviço, o controller não terá um Repositório para persistir seus dados, visto que não há uma entidade relacionada ao contexto, todavia, será possível efetuar operações com outros serviços à partir do serviço RelatorioServico. Veja mais sobre serviços em [Serviço](Servico)

## Importante 1
Não é permitida a criação de mais que um controller para um mesmo tipo de entidade. Por exemplo, não se pode criar algo como exemplo abaixo:

````Csharp
public class Cliente1Controller : DnApiController<Cliente>{}
public class Cliente2Controller : DnApiController<Cliente>{}
````
Cada entidade deve ter somente um controller.

## Importante 2
Há uma blindagem no contexto de um controller que faz com que ele não consiga ter acesso a serviços que não são pertinentes ao seu contexto próprio. Por exemplo: Um controller de *Cliente* não consegue ter acesso a um serviço de *Usuário*, mas somente ao seu próprio serviço (Serviço de cliente). Para ter acesso ao serviço de usuários, o controller de cliente deve acessar seu próprio serviço que por sua vez fará o acesso por meio de injeção de dependêncio ao serviço de usuário.
Essa é uma garantia do emprego de boas práticas.

### Criação automática do controller

Sempre que uma [entidade](Entidade) é criada, a arquitetura pressupõe que uma API será criada para esta entidade. Logo, na inicialização da arquitetura, é feita uma varredura embusca de controllers que forneçam suporte às entidades do sistema. Caso haja uma ou mais entidades no sistema sem controller associado, a arquitetura criará o controller respectivo a cada entidade em tempo de execução. Veja um exemplo:

````Csharp
using dn32.infra;
using System.ComponentModel.DataAnnotations;

public class Cliente : DnEntidade
{
    [Key]
    public int Id { get; set; }

    public string Email { get; set; }

    public string Name { get; set; }
}
````
Supondo que a classe acima não possua um controller associado a ela (controller que herde de *DnController\<Cliente\>* ou superior), um controller será criado automaticamente para esta entidade.

Por padrão, o controller criado será um **DnApiController\<Cliente\>**, mas é possível definir um tipo preferido por meio do método **DefinirTipoGenericoDeController** na inicialização da arquitetura. Veja o exemplo:

````Csharp
public static void DnConfigureServicos(this IServicoCollection Servicos)
{
    var builder = Servicos
        .AdicionarDnDoc()
        .AddControllersWithViews();

    builder
        .AdicionarDnArquitetura()
        .AdicionarEntityFramework()
        .DefinirTipoGenericoDeController<MeuTipoDeControllerBase>()
        .AdicionarStringDeConexao<EfContextSqLite>("Data Source=bd.sqlite")
        .Compilar();
}

public class MeuTipoDeControllerBase : DnControllerBase 
{ 

}
````

Caso deseje que uma entidade não tenha um controller, faça uso do atributo **[DnControllerApi(gerarAutomaticamente: false)]** acima da classe da entidade, conforme exemplo abaixo:

````Csharp
using dn32.infra;
using System.ComponentModel.DataAnnotations;

[DnControllerApi(gerarAutomaticamente: false)]
public class EntidadeSemAPI : DnEntidade
{
    [Key]
    public int Id { get; set; }

    public string Email { get; set; }

    public string Name { get; set; }
}
````

Pra prosseguir, veja o item [Serviços](Servico)