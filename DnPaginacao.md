Todas as consultas que retornam listas do banco de dados são paginadas, portanto é importante compreender o objeto DnPaginacao.
 Veja no exemplo abaixo como é simples efetuar uma consulta paginada:

```Csharp
[Route("/api/[controller]/[action]")]
public class ClienteController : DnController<Cliente>
{
    [HttpPost]
    public async Task<Cliente> Adicionar([FromBody] Cliente cliente)
    {
        return await Servico.AdicionarAsync(cliente);
    }

    //Exemplo: http://localhost:5000/api/cliente/Listar?paginaAtual=1
    [HttpGet]
    public async Task<List<Cliente>> Listar(int paginaAtual)
    {
        var paginacao = DnPaginacao.Criar(paginaAtual);
        var spec = CriarEspecificacao<DnTudoEspecificacao<Cliente>>();
        return await Servico.ListarAsync(spec, paginacao);
    }
}
```

O método `DnPaginacao.Criar` aceita os seguintes parâmetros:

        public static DnPaginacao Criar(int paginaAtual, bool iniciaComZero, int itensPorPagina, bool liberarMaisDe100Itens = false);

| Parâmetro                     | Descrição                                                  | Valor padrão |
| -------------------------- | -------------------------------------------------------- | ---------------|
| **paginaAtual**               | O número da página atual da consulta | N/A |
| **iniciaComZero** | Se a primeira página é a página 0. Quando falso, a primeira página será a página 1 | false |
| **itensPorPagina** | A quantidade de itens por página | 10 |
| **liberarMaisDe100Itens** | Se permite mais de 100 itens por página (Cuidade com a performance do sistema permitindo isto) | false |

Existe uma forma ainda mais fácil de efetuar consultas paginadas. Basta chamar a action com os parâmetros desejados e a arquitetura cuidará de criar o objeto de paginação:

```Csharp
[Route("/api/[controller]/[action]")]
public class ClienteController : DnController<Cliente>
{
    [HttpPost]
    public async Task<Cliente> Adicionar([FromBody] Cliente cliente)
    {
        return await Servico.AdicionarAsync(cliente);
    }

    //Exemplo: http://localhost:5000/api/cliente/Listar?paginaAtual=1
    [HttpGet]
    public async Task<List<Cliente>> Listar(int paginaAtual)
    {
        var paginacao = DnPaginacao.Criar(paginaAtual);
        var spec = CriarEspecificacao<DnTudoEspecificacao<Cliente>>();
        return await Servico.ListarAsync(spec, paginacao);
    }

    //Exemplo: http://localhost:5000/api/cliente/ListarPaginacaoPorParametro?paginaAtual=2&itensPorPagina=5&iniciaComZero=true
    [HttpGet]
    [HttpPost]
    public async Task<List<Cliente>> ListarPaginacaoPorParametro()
    {
        var spec = CriarEspecificacao<DnTudoEspecificacao<Cliente>>();
        return await Servico.ListarAsync(spec);
    }
}
```

O primeiro exemplo do código acima é igual ao citado anteriormente, o segundo exemplo (`ListarPaginacaoPorParametro`), mostra que é possível enviar qualquer um dos parâmetros da tabela acima via QueryString sem a necessidade de se preocupara com o tratamento deles, pois a arquitetura cuidará disso.

Os parâmetros podem ser enviados não somente por QueryString, mas por qualquer um dos seguintes métodos:
* QueryString
* Header
* FormData
