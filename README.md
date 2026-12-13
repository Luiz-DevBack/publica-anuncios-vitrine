# Publica Anúncios

App desktop (Windows, .NET 8 + Avalonia) para uma designer criar e publicar anúncios de produtos no
Mercado Livre nas contas de clientes que autorizam o acesso via OAuth.

![Anúncios](prints/04-anuncios.png)

## O que faz

- **Importa o briefing do cliente** (respostas de um Google Forms): cada resposta vira um anúncio em rascunho.
- **Organiza as fotos** arrastando para mudar a ordem e escolher a capa.
- **Gera título, palavras-chave, descrição e ficha técnica** a partir do briefing, para revisão da designer.
- **Calcula preço e promoção** com custo, imposto, margem e tarifa do Mercado Livre.
- **Valida e publica pela API oficial do Mercado Livre.** O anúncio é sempre criado **pausado**, para revisão
  antes de ir ao ar.

## Como funciona

1. A designer cadastra o cliente no app.
2. O cliente entra na própria conta do Mercado Livre e clica em **Permitir** na página oficial de autorização (OAuth).
   O app nunca vê nem guarda a senha dele.
3. A designer importa o briefing, revisa fotos, textos e preço, valida e publica.
4. O anúncio é criado pausado na conta do cliente; o cliente ou a designer ativam no Mercado Livre depois de conferir.

## Privacidade

- Os dados ficam **só no computador da usuária** (banco local). Não há servidor nem nuvem do app.
- Os tokens de acesso são guardados **criptografados** no computador.
- O app só acessa as contas que deram **"Permitir"** na página de autorização do Mercado Livre, e só para criar
  e gerenciar os anúncios dessas contas.
- O cliente pode **revogar o acesso a qualquer momento** nas configurações de segurança da conta do Mercado Livre
  (aplicativos conectados).

## Telas

> Todas as telas abaixo usam dados fictícios (clientes, produtos, preços e configurações de exemplo).

**Clientes:** cada cliente conecta a própria conta do Mercado Livre.

![Clientes](prints/01-clientes.png)

**Conectar a conta do cliente:** autorização pelo OAuth oficial do Mercado Livre.

![Conectar conta do Mercado Livre](prints/02-conectar-conta-ml.png)

**Importar briefing:** respostas do formulário do cliente viram anúncios em rascunho.

![Importar briefing](prints/03-importar-briefing.png)

**Anúncios:** rascunhos, prontos, publicados (pausados) e os que precisam de ajuste.

![Anúncios](prints/04-anuncios.png)

**Editar anúncio · fotos:** arraste para ordenar; prévia de como fica no Mercado Livre.

![Editar anúncio · fotos](prints/05-editar-fotos.png)

**Editar anúncio · título e categoria:** título dentro do limite de 60 caracteres e categoria sugerida pelo Mercado Livre.

![Editar anúncio · título](prints/06-editar-titulo.png)

**Editar anúncio · preço e promoção:** custo, imposto, margem, tarifa e frete; preço cheio e preço da promoção.

![Editar anúncio · preço e promoção](prints/07-editar-preco-promocao.png)

**Revisar e publicar:** validação no Mercado Livre e publicação pausada na conta do cliente.

![Revisar e publicar](prints/08-revisar-e-publicar.png)

**Publicado pausado:** o anúncio foi criado e pausado para revisão.

![Publicado pausado](prints/09-publicado-pausado.png)

**Configurações:** credenciais do app e preferências, guardadas criptografadas no computador.

![Configurações](prints/10-configuracoes.png)

## Contato

Perfil no GitHub: [@Luiz-DevBack](https://github.com/Luiz-DevBack)
