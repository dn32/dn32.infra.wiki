A propriedade HttpContext proveniente do controller está disponível em todos os serviços e repositórios.

A propriedade HttpContextLocal está disponível para acesso direto de qualquer serviço, podendo dai obter dados do contexto da aplicação, como o Request, Response, User, etc.

Veja como é simples acessar o *User*.

```C++
public class UserService : DnServico<Cliente>
{
    public void OperacaoDeTeste()
    {
       var user = HttpContextLocal.User;
    }
}
```
A propriedade HttpContextLocal é a mesma obtida no controller acessando diretamente HttpContext.

No repositório a propriedade pode ser obtira da seguinte forma: `Servico.SessaoDaRequisicao.HttpContextLocal`.

