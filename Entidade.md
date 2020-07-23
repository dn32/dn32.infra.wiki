Sempre que for necessário representar um objeto que represente uma entidade de banco de dados, a arquitetura representa esse item como **Entidade**.

Todas as entidades devem herdar de **DnEntidade** ou superiores.
Para que a arquitetura consiga tratar os dados de forma homogênea, faz-se necessário herdar sempre que possível de *DnEntidade*.

Vaja a hierarquia:

`Cliente < DnEntidade < EntidadeBase`

A implementação fica como a seguir:
````Csharp
public class Cliente : DnEntidade
{
    [Key]
    public int Id { get; set; }

    public string Email { get; set; }

    public string Nome { get; set; }
}
````

> **Referência**:
> Toda entidade que represente um objeto que será salvo no banco de dados deve ter um ou mais identificadores (no exemplo é o _Id_) para que o orquestrador de dados da
> arquitetura consiga individualizar os dados de representação da
> entidade, portanto, uma propriedade do tipo que represente um
> identificador é obrigatória. Sempre identifique á com o atributo [Key], como no exemplo.

É possível também definir chave composta. Nesse caso, faz-se necessário informar a ordem das chaves. 
Veja um exemplo:

````C#
public class Cliente : DnEntidade
{
    [Key, Column(Order = 0)]
    public int IdDoCliente { get; set; }

    [Key, Column(Order = 1)]
    public int TipoDeCliente { get; set; }

    public string Email { get; set; }

    public string Nome { get; set; }
}
````

---

##### Entidades que herdem de *DnEntidade* serão automaticamente adicionadas no contexto da aplicação para operações com banco de dados.
O mapeamento para o banco de dados será feito de forma automática, portando, caso o nome da tabela ou coluna do banco de dados não seja igual ao nome da propriedade, faz-se necessário decorar a entidade com alguns atributos conforme exemplo abaixo:
```C#
[Table("clientes")]
public class Cliente : DnEntidade
{
    [Key]
    [Column("identificador")]
    public int Id { get; set; }

    [Column("email_do_cliente")]
    public string Email { get; set; }

    [Column("nome_do_cliente")]
    public string Nome { get; set; }
}
```
Note que estamos usando

**Table**: pra definir o nome da tabela ou view. Quando não informado, o nome da classe é utilizado

**Key**: pra definir que é a chave primária da tabela.

**Column**: pra definir o nome da coluna no banco de dados referente a essa propriedade. Quando não informado, o nome da propriedade é utilidado.

---

Caso deseja criar entidades que não tenham interação com banco de dados, existem algumas formas de se fazer.
 

1. Criando uma classe abstrata que herde de _DnEntidade_.
```CSharp
public abstract class Relatorio : DnEntidade
{
    public int QuantidadeDeItens { get; set; }
}
```
2.  Criando uma classe concreta que herde diretamente de *BaseEntity*.
Veja a hierarquia:

 `Relatorio < EntidadeBase`

```CSharp
public class Relatorio : EntidadeBase
{
    public int QuantidadeDeItens { get; set; }
}
```
3.  Fazendo uso do atributo NotMapped.
```CSharp
[NotMapped]
public class Relatorio : DnEntidade
{
    public int QuantidadeDeItens { get; set; }
}
```
>Note que esse atributo não se propaga para quem herde de *Relatorio*, Somente é válido para essa classe em específico.
>Se deseja propagação, utilize o modelo de herança de `EntidadeBase`.
>
---

O atributo **[DnRequerido](DnRequerido)** permite indicar que uma propriedade deve ser de preenchimento obrigatório, mesmo que no banco de dados não seja.
A validação dessa propriedade pela arquitetura, leva em conta valores padrão como sendo não preenchimento. Por exemplo: Uma propriedade do tipo int com valor 0, é consideráda como não preenchida.
A inconsistência de validação para o caso de não preenchimento é do tipo **[DnCampoDeTelaRequeridoErroDeValidacao](DnCampoDeTelaRequeridoErroDeValidacao)**

Veja o exemplo:
````CSharp
public class Cliente : DnEntidade
{
    [Key]
    public int Id { get; set; }

    public string Email { get; set; }

    [DnRequerido]
    public string Nome { get; set; }
}
````

---

O atributo **[DnCriarValorRandomicoAoAdicionarEntidade](DnCriarValorRandomicoAoAdicionarEntidade)** indica que a arquitetura deve gerar de forma automática, um valor randômico para ser usado como chave da entidade. Veja o exemplo:
````CSharp
public class Cliente : DnEntidade
{
    [Key]
    [DnCriarValorRandomicoAoAdicionarEntidade(tamanhoMaximo: 20)]
    public string Identificador { get; set; }

    public string Email { get; set; }

    public string Nome { get; set; }
}

````
A propriedade tamanhoMaximo é opcional e indica o tamanho máximo do valor a ser gerado.

No exemplo acima, ao cadastrar uma entidade, a arquitetura cuidará de gerar de forma automática um valor para a propriedade _Identificador_ com tamanho de 20 caracteres.
Esse valor será exclusivo, com base em valores já existentes no banco de dados.
Esse atributo pode ser usado em propriedades dos tipos **int, double** e **string**.

---

O atributo **[DnChaveUnica](DnChaveUnica)** permite indicar que uma propriedade não deve permitir repetir o mesmo valor. Veja o exemplo de uso:
````C#
public class Cliente : DnEntidade
{
    [Key]
    public int Id { get; set; }

    [DnChaveUnica]
    public string Email { get; set; }

    public string Nome { get; set; }
}
````
No exemplo acima, caso tente gravar o mesmo email mais de uma vez, a seguinte inconsistência será acionada **[DnEntidadeExisteErroDeValidacao](DnEntidadeExisteErroDeValidacao)**.

---

O atributo **[DnBuscavel](DnBuscavel)** permite indicar que uma propriedade será alvo de consulta por termo.
Ao decorar uma propriedade com esse atributo, quando uma API é criada à partir dessa entidade, os end-points **[BuscarPorTermo](BuscarPorTermo)** e **[ListarPorTermo](ListarPorTermo)** passam a fazer consulta por termo nessa propriedade.
````C#
public class Cliente : DnEntidade
{
    [Key]
    public int Id { get; set; }

    [DnBuscavel]
    public string Email { get; set; }

    public string Nome { get; set; }
}
````
> **Referência**:
> O atributo _DnBuscavel_ pode ser utilizado por qualquer número de propriedades, porém, só deve ser utilizado em atributos do tipo **String**.

---

##### Todos os atributos do Entity Framework pode ser utilizados em qualquer entidade sem problemas.

##### Os atributos mencionados podem ser utilizados de forma mista nas entidades
---
Pra prosseguir, veja o item [Especificação](Especificação)
