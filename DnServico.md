Vários métodos e propriedades estarão disponíveis para execução direto do controlador, ou de dentro do próprio serviço que herde de DnServico<T>. São eles:

```Csharp
// Permite acesso à camada de validação
protected internal DnValidacao<T> Validacao { get set }

// Permite acesso à camada de repositório
protected internal DnRepositorio<T> Repositorio { get set }

// Adiciona uma entidade no banco de dados e retorna a entidade adicionada
public virtual Task<T> AdicionarAsync(T entidade);

// Adiciona uma lista de entidades no banco de dados
public virtual Task AdicionarListaAsync(params T[] entidades);

// Adiciona uma entidade no banco de dados, ou caso exista uma entidade com as chaves informadas, atualiza essa entidade
public virtual Task<T> AdidionarOuAtualizarAsync(T entidade);

// Atualiza uma entidade do banco de dados
public virtual Task<T> AtualizarAsync(T entidade);

// Atualiza uma lista de entidades do banco de dados
public virtual Task AtualizarListaAsync(params T[] entidades);

// Busca uma entidade no banco de dados com base em suas chaves
public virtual Task<T> BuscarAsync(T entidade, bool checarId = true, bool desanexar = true);

// Elimina todos os registros desse tipo de entidade do banco de dados "truncate"
public virtual Task EliminarTudoAsync(string APAGAR_TUDO);

// Verifica se uma entidade existe no banco de dados com base em uma especificação de consulta com vínculo indireto da entidade do escopo
public virtual Task<bool> ExisteAlternativoAsync<TO>(IDnEspecificacaoBase especificacao);

// Verifica se uma entidade existe no banco de dados com base em suas chaves
public virtual Task<bool> ExisteAsync(T entidade, bool incluirExcluidosLogicamente = false);

// Verifica se uma entidade existe no banco de dados com base em uma especificação
public virtual Task<bool> ExisteAsync(IDnEspecificacaoBase especificacao);

// Verifica se existe somente uma entidade no banco de dados com base em suas chaves
public virtual Task<bool> HaSomenteUmAsync(T entidade, bool incluirExcluidosLogicamente = false);

// Lista as entidades com base em uma especificação de consulta com vínculo indireto da entidade do escopo
public virtual Task<List<TO>> ListarAlternativoAsync<TO>(IDnEspecificacaoAlternativaGenerica<TO> especificacao, DnPaginacao paginacao = null);

// Lista as entidades com base em uma especificação
public virtual Task<List<T>> ListarAsync(IDnEspecificacao especificacao, DnPaginacao pagination = null);

// Obtém a primeira entidade com base em uma especificação de consulta com vínculo indireto da entidade do escopo
public virtual Task<TO> PrimeiroOuPadraoAlternativoAsync<TO>(IDnEspecificacaoAlternativaGenerica<TO> especificacao);

// Obtém a primeira entidade com base em uma especificação
public virtual Task<T> PrimeiroOuPadraoAsync(IDnEspecificacao especificacao);

// Obtém a quantidade de entidades com base em uma especificação de consulta com vínculo indireto da entidade do escopo
public virtual Task<int> QuantidadeAlternativoAsync<TO>(IDnEspecificacaoAlternativaGenerica<TO> especificacao);

// Obtém a quantidade de entidades no banco de dados com base em suas chaves
public virtual Task<int> QuantidadeAsync(T entidade, bool incluirExcluidosLogicamente = false);

// Obtém a quantidade de entidades com base em uma especificação
public virtual Task<int> QuantidadeAsync(IDnEspecificacao especificacao);

// Obtém a quantidade de entidades
public virtual Task<int> QuantidadeTotalAsync();

// Remove uma entidade com base em suas chaves
public virtual Task<T> RemoverAsync(T entidade);

// Remove uma lista de entidades com base em uma especificação
public virtual void RemoverLista(IDnEspecificacao especificacao);

// Remove uma lista de entidades com base em uma suas chaves
public virtual Task RemoverListaAsync(params T[] entidades);

// Obtém uma entidade com base em uma especificação de consulta com vínculo indireto da entidade do escopo
public virtual Task<TO> UnicoOuPadraoAlternativoAsync<TO>(IDnEspecificacaoAlternativaGenerica<TO> especificacao);

// Obtém uma entidade com base em uma especificação
public virtual Task<T> UnicoOuPadraoAsync(IDnEspecificacao especificacao);

// Método invocado sempre que uma entidade é salva no banco de dados
protected virtual Task Salvo(T entidade);

// Método invocado antes que uma entidade seja salva no banco de dados
protected virtual void TransformarParaSalvar(T entidade, bool? ehAtualizacao);

// Método invocado sempre que uma valor é consultada no banco de dados, neste caso o valor obtido é um objeto fora do contexto da entidade principal
protected virtual void TransformarResultadoDaConsulta<TO>(TO entidade);

// Método invocado sempre que uma entidade é consultada no banco de dados
protected virtual void TransformarResultadoDaConsulta(T entidade);
```
Veja um exemplo de como utilizar o método ExisteAsync para vericar se um determinado cliente está cadastrado no banco de dados:

```Csharp
public class ClienteController : DnController<Cliente>
{
    [HttpGet]
    public async Task<bool> VerificarSeClienteExistePeloId(int clienteId)
    {
        return await Servico.ExisteAsync(new Cliente { Id = clienteId });
    }
}
```

Lembrando que o no exemplo acima, a propriedade `Servico` é um `DnServico<Cliente>` ou um serviço customizado de cliente que obrigatoriamente herda de `DnServico<Cliente>`. Todos os métodos acima podem ser utilizados à partir do controller ou de dentro do serviço customizado, de onde se deve chamar por `base.ExisteAsync`.