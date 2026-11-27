# UniAgent

Plugin oficial de conversa do Uni. Uma experiência de chat compacta e acolhedora, com identidade grafite e âmbar, mascote pixelado Nubi, status de atividade, seletor de modelos e configurações de provedor.

## Instalação

No Uni, escolha **UniAgent** entre os plugins essenciais. Também é possível instalar diretamente pelo repositório: `https://github.com/Projeto-Uni-Devs/uni-agent`.

## Recursos

- API OpenAI-compatible e busca de modelos pelo endpoint `/models`.
- Seletor de modelo pesquisável fora da barra de mensagem.
- Ferramentas e plugins autorizados sob controle explícito.
- Status de atividade e mascote interativo Nubi.
- Tela de boas-vindas com sugestões rápidas de conversa.
- Configuração salva localmente em `~/.uni/ai.json`; a chave fica protegida com permissão `0600`.

O plugin usa a ponte isolada do dashboard do Uni e não executa shell arbitrário.
