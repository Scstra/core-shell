# @semcostura/core-shell

Topo unificado do CORERX. Fonte única do header usado por **Customers**,
**Commerce**, **Supply**, **Insights**, **Amplify**, **CX**, **Work**, **Creators**,
**Search** e **Fiscal**.

## Por que fonte e não build

O pacote publica TypeScript/TSX cru (`main` aponta para `src/index.ts`), sem
etapa de build. Os consumidores são projetos Vite que já transpilam TSX, e
uma etapa de build aqui só acrescentaria uma versão para manter desatualizada.
Quem consumir por outro bundler precisa incluir este pacote na transpilação.

O topo segue a referência do Insights: altura fixa de 44 px, marca de 14 px
desde o primeiro quadro e busca em formato de lupa em telas estreitas.
Use `--core-header-h` nos deslocamentos do menu lateral.

## Uso

```tsx
import { CoreHeader, resolveSystemUrls } from '@semcostura/core-shell';
import '@semcostura/core-shell/core-shell.css';

<CoreHeader
  system="supply"
  systemUrls={resolveSystemUrls(import.meta.env)}
  user={{ name: perfil?.name, email: usuario?.email }}
  section="Estoque"
  onSignOut={sair}
/>
```

Os dez sistemas aparecem por padrão. Um produto pode ocultar módulos com
`hiddenSystems`:

```tsx
<CoreHeader
  system="customers"
  systemUrls={resolveSystemUrls(import.meta.env)}
  hiddenSystems={["insights"]}
/>
```

No seletor, o sistema atual aparece sempre primeiro. Os demais são exibidos em
ordem alfabética.

O componente não importa roteador nem cliente de autenticação: navegação entre
sistemas é `<a href>` (domínios diferentes), e identidade entra por prop. Foi
essa restrição que permitiu o mesmo código rodar no Customers
(`@tanstack/react-router`) e no Supply (`react-router-dom`).

## URLs dos sistemas

O pacote usa como fallback os endereços publicados dos projetos oficiais no
Lovable. Variáveis de ambiente podem promover domínios próprios sem exigir uma
nova versão do pacote:

```
VITE_CORE_URL_CUSTOMERS=https://...
VITE_CORE_URL_COMMERCE=https://...
VITE_CORE_URL_SUPPLY=https://pcp.semcostura.com
VITE_CORE_URL_INSIGHTS=https://...
VITE_CORE_URL_ADS=https://...
VITE_CORE_URL_CX=https://cx.semcostura.com
VITE_CORE_URL_WORK=https://work.semcostura.com
VITE_CORE_URL_CREATORS=https://creators.semcostura.com
VITE_CORE_URL_SEARCH=https://search-semcostura.lovable.app
VITE_CORE_URL_FISCAL=https://fiscal.semcostura.com
```

Sem prefixo `VITE_` também funciona (`CORE_URL_SUPPLY`), para consumidor que não
seja Vite. Sistema sem URL aparece no trocador **desabilitado**, com o motivo —
link morto faz o operador desconfiar do menu inteiro.

Creators aparece no seletor a partir da versão 2.8.0, apontando para
`https://creators.semcostura.com`, publicado e verificado em 29/09/2026.
`VITE_CORE_URL_CREATORS` (ou `CORE_URL_CREATORS`) permite trocar o endereço
por ambiente. No próprio Creators, passe sua URL no mapa `systemUrls`.

## Modo quiosque

O pacote não tem "modo quiosque": quem decide é o hospedeiro, simplesmente não
renderizando o `CoreHeader`. É o caso do Modo Separação do Supply, que roda em
tela cheia na estação de corte.

## Login compartilhado

`CoreLoginLayout` reproduz a referência Creators e importa CSS próprio, limitado ao prefixo `core-login`. Uso:

```tsx
<CoreLoginLayout systemName="Work" description="Trabalho e melhorias da Sem Costura."
  title={sent ? 'Confira seu e-mail' : 'Entre com seu e-mail'} busy={busy}>
  <form onSubmit={sendLink}>{/* formulário e estados do sistema */}</form>
</CoreLoginLayout>
```

Use `type="submit"` nos botões primários e `type="button"` nos secundários. O pacote não envia e-mails, não mantém sessões, não verifica códigos nem concede acesso. `subtitle` e `note` são ajustáveis para preservar mensagens específicas de autorização.

## Fiscal

`fiscal` identifica o aplicativo fiscal, contábil e financeiro. A URL canônica
planejada é `https://fiscal.semcostura.com`; o domínio e o aplicativo ainda
precisam de verificação operacional antes da adoção desta revisão nos
consumidores em produção. `VITE_CORE_URL_FISCAL` / `CORE_URL_FISCAL` permite
apontar para o ambiente validado. O catálogo não concede permissões nem
compartilha sessões: autenticação e autorização continuam no Fiscal.
