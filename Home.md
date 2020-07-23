Welcome to the dn32.infra wiki!
# dn32 infra

[Código de exemplo desta página](https://github.com/dn32/dn32.infra.exemplos/tree/master/010-APISimples)

#### [Veja todos os exemplos clicando aqui](https://github.com/dn32/dn32.infra.exemplos)


Ferramentas necessárias:
- Visual Studio 2019 ou Visual Studio Code

---


Os seguintes frameworks são compatíveis:
 - **Net Core 3.1+**

---

dn32 infra é uma arquitetura que pretende facilitar a forma como aplicações net core são desenvolvidas, aplicando conceitos de encapsulamento de contexto, divisão de camas de aplicação e facilitando o uso de recursos compartilhados entre as camadas.

Dividimos as camadas por por ordem de execução em:
* Controller
* Serviço
* Validação
* Repositório

Todas as camadas são de uso opcional e quando não codificada, uma classe padrão da arquitetura assumirá seu papel. Por exemplo: Se não tiver uma camada de repositório para a entidade "Cliente" e necessitar salvar Cliente no banco de dados, uma classe do tipo DnRepositorio<Cliente> assumirá o papel de repositório de Cliente. Esta observação é válida para todas as camadas.

Abaixo segue a lista de todos os pacotes oficiais da arquitetura. Eles podem ser instalados de acordo com a necessidade do projeto.

* https://www.nuget.org/packages/dn32.infra/

* https://www.nuget.org/packages/dn32.infra.nucleo/

* https://www.nuget.org/packages/dn32.infra.Doc/

* https://www.nuget.org/packages/dn32.infra.EntityFramework/
* https://www.nuget.org/packages/dn32.infra.EntityFramework.MemoryDatabase/
* https://www.nuget.org/packages/dn32.infra.EntityFramework.Oracle/
* https://www.nuget.org/packages/dn32.infra.EntityFramework.PostgreSQL/
* https://www.nuget.org/packages/dn32.infra.EntityFramework.SqLite/
* https://www.nuget.org/packages/dn32.infra.EntityFramework.SqlServer/
* https://www.nuget.org/packages/dn32.infra.RavenDB/
* https://www.nuget.org/packages/dn32.infra.Redis/
* https://www.nuget.org/packages/dn32.infra.Teste/


Iniciaremos criando uma simples API com a dn infra como base.

O código fonte desse exemplo está dispoível aqui: [api simples](https://github.com/dn32/dn32.infra.exemplos/tree/master/01-api-simples)

Seguem os passos para o desenvolvimento desse projeto:

#### 1. Criação de um novo projeto do tipo Asp.Net Core - API
#### 2. Instalação dos pacotes da arquitetura
````XML
  <ItemGroup>
    <PackageReference Include="dn32.infra.Doc" Version="xxxxxxx" />
    <PackageReference Include="dn32.infra.EntityFramework.SqLite" Version="xxxxxxx" />
  </ItemGroup>
````
> Altere **xxxxxxx** para o número da versão mais recente encontrada nos endereços do nuget mencionados mais acima.

| Pacote                     | Recurso                                                  |
| -------------------------- | -------------------------------------------------------- |
| **Core.Doc**               | O pacote de documentação da API                          |
| **EntityFramework.SqLite** | O pacote de dependências do Entity Framework para SqLite |

___
O único namespace que a arquitetura possui é **dn32.infra**, portanto, sempre deve-se referencia-lo como exemplo abaixo:

````CSharp
using dn32.infra;
````
#### 3. Inicialização da arquitetura
````CSharp
public static class InicializarArquitetura
{
    public static void DnConfigureServicos(this IServicoCollection Servicos)
    {
        var builder = Servicos
            .AdicionarDnDoc() // Adiciona o documentador de API
            .AddControllersWithViews();

        builder
            .AdicionarDnArquitetura()
            .AdicionarEntityFramework()
            .AdicionarStringDeConexao<EfContextSqLite>("Data Source=bd.sqlite") // Adiciona um a string de conexão para um tipo de banco de dados.
            .Compilar();
    }

    public static void DnConfigure(this IApplicationBuilder app)
    {
        app.UsarDnDoc(); // Inicializa o documentador de API. ele será executado em http://localhost:5000/dndoc
    }
}
````

| Método                        | Recurso                                                                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **AdicionarDnDoc**            | Indica o início da documentação para API                                                                                  |
| **AdicionarDnArquitetura**    | Indica o início da arquitetura                                                                                            |
| **AdicionarEntityFramework**  | Indica o uso de Entity Framework pela arquitetura                                                                         |
| **AdicionarStringDeConexao**  | Adiciona uma conexão de banco de dados à arquitetura. Veja as opções de conexão em [Conexões de banco de dados](conexoes) |
| **Compilar**                  | Valida a arquitetura e inicializa os tipos dinâmicos                                                                      |
| **UsarDnDoc**                 | Inicializa a documentação de API. Veja mais em [Documentação da API](dndoc)]                                                                              |

___

#### 4. Criação de uma entidade
````CSharp
[Table ("clientes")]
public class Cliente : DnEntidade {
    [Key]
    public int Id { get; set; }

    public string Nome { get; set; }
}
````

**DnEntidade** Indica que essa é uma entidade real para a arquitetura.
Entidades reais são automaticamente mapeadas para o banco de dados e API. Veja mais sobre entidades em [Entidade](entidade).

Ao executar essa aplicação, um end-point é disponibilizado no endereço: http://localhost:5000/dndoc

Ao acessar o end-point, percebe-se que um serviço do tipo Cliente se torna disponível, 
de forma a permitir acesso a vários endpoints dessa entidade.

Segue alguns exemplos de end-points disponíveis:

http://localhost:5000/api/Cliente/Exemplo

```Json
{
    "id": 1162177874,
    "nome": "nOgjpqByABSapoUP6yw2tRWHTTg74QQcBfqswbmoiJrSqMhCAbgCs8wV1YQWJC2s"
}
```

http://localhost:5000/api/Cliente/QuantidadeTotal

```Json
{
    "dados": 0
}
```

http://localhost:5000/api/Cliente/List

```Json
{
    "paginacao": {
    "quantidadeTotalDeItens": 0,
    "iniciaComZero": true,
    "salto": 0,
    "itensPorPagina": 20,
    "paginaAtual": 0,
    "numeroDePaginas": 0,
    "duracaoDaConsultaNoBDEmMs": 0
},
    "dados": []
}
```

Ao acessar pela primeira ver um end-point que necessida de acesso ao banco de dados, um banco de dados é criado de acordo com a string de conexão fornecida
### Está tudo pronto para iniciarmos o trabalho.
---
Não é obrigatória a criação de mais nenhum arquivo para o funcionamento básico da entidade *Cliente*, 
mas se for necessário tratar uma regra de validação, regra de negócio, ou algo mais específico, 
faz-se necessário criar itens customizador. Veremos como criar cada um deles mais adiante.

É necessário entender cada ponto da arquitetura para executar com sucesso os procedimentos necessários 
para o desenvolvimento de um sistema limpo e bem feito com ela.
Vamos fazer uma abordagem mais detalhada nos próximos tópicos.

Sempre no rodapé da página será apresentado o item que deve ser visto após o atual para 
facilitar a sequência de atendimento.

Para facilitar o fluxo de aprendizado, sempre que uma informação não necessária 
para o entendimento geral da arquitetura, esse será marcado como Referência.
Veja um exemplo abaixo:

> **Referência**:
> Informações de referência são para consulta em momentos de necessidade e não para aprendizado imediato.

---
Pra prosseguir, veja o item [Entidade](Entidade)