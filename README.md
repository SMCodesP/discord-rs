# discord-rs

Cliente de Discord para desktop escrito em Rust, sem Electron. A interface é desenhada na GPU com o [GPUI](https://gpui.rs/), o framework do editor Zed.

Comecei este projeto para estudar interface nativa, áudio em tempo real e protocolos de rede em Rust. É um projeto pessoal em desenvolvimento, sem versão estável.

> **Aviso:** projeto não oficial, sem vínculo com a Discord Inc. Os termos do Discord não permitem usar contas de usuário em clientes de terceiros, e a conta pode ser suspensa. Para testar, use um bot criado no [Developer Portal](https://discord.com/developers/applications).

## O que tem aqui

- **Chat:** histórico, markdown, reações, respostas, anexos, busca e figurinhas.
- **Voz:** captura e reprodução de áudio, mixer, Opus e criptografia de ponta a ponta com o protocolo DAVE (MLS), usando a crate `davey`.
- **Vídeo:** captura de câmera por V4L2 e de tela por PipeWire ou X11.
- **Rede:** API REST v10 e Gateway por WebSocket, com controle de limite de requisições e cache de mídia.
- **Idiomas:** português e inglês.

O desenvolvimento e os testes são feitos no Linux.

## Rodando

Você precisa do Rust 1.85 ou mais novo (edição 2024). No Arch ou Manjaro:

```bash
sudo pacman -S --needed base-devel clang vulkan-devel pipewire wayland alsa-lib opus
cargo run
```

O token pode ser informado na tela de login ou pela variável `DISCORD_TOKEN`. Ele fica salvo em `~/.config/discord-rs/auth.json`, com permissão de leitura só para o seu usuário.

## Testes

```bash
RUST_MIN_STACK=67108864 cargo test
```

Boa parte dos testes usa um provedor falso (`src/protocol/mock_provider.rs`), sem precisar de conta do Discord.

## Organização do código

| Pasta | Conteúdo |
|---|---|
| `src/app` | janela principal, barras laterais, configurações e estado |
| `src/chat` | lista de mensagens, editor, markdown e busca |
| `src/components` | botões, avatares, modais e outros componentes visuais |
| `src/domain` | tipos do domínio, como servidor, canal e mensagem |
| `src/protocol` | REST, Gateway, autenticação, voz e cache |
| `src/media` | áudio: dispositivos, codec, mixer e reamostragem |
| `src/capture` | câmera e tela |
| `src/tokens` | cores, tipografia e espaçamentos |

As especificações e pendências estão em [`docs/`](docs).

## Licença

MIT ou Apache 2.0, à sua escolha.
