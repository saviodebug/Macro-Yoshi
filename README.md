<div align="center">

# YOSHI Control Studio

**Macros, perfis personalizados e configurações de entrada em uma única interface.**

[![Versão oficial](https://img.shields.io/github/v/release/saviodebug/Macro-Yoshi?label=vers%C3%A3o&color=9250d2)](https://github.com/saviodebug/Macro-Yoshi/releases/latest)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%20x64-9250d2)
[![Suporte no Discord](https://img.shields.io/badge/suporte-Discord-5865F2?logo=discord&logoColor=white)](https://discord.gg/8g9PHQnTaC)

### [↓ Baixar a versão oficial](https://github.com/saviodebug/Macro-Yoshi/releases/latest) · [Suporte no Discord](https://discord.gg/8g9PHQnTaC) · [Tutorial em vídeo](https://youtu.be/k1Yi3AI_Et0)

</div>

## Sumário

- [Sobre](#sobre-o-yoshi)
- [Requisitos](#requisitos)
- [Como comprar](#como-comprar)
- [Instalação](#instalação)
- [Primeiro uso](#primeiro-uso)
- [Atualizações](#atualizações)
- [Dados de hardware](#dados-de-hardware)
- [Problemas comuns](#problemas-comuns)
- [Segurança](#segurança)
- [Suporte](#suporte)
- [Licença](#licença)

## Sobre o YOSHI

O YOSHI reúne ferramentas de personalização de funções, perfis e controles de entrada. A interface mantém suas configurações organizadas para alternar entre diferentes formas de uso.

A versão estável inclui:

- Macros de corrida, Auto Aim, Litefoot e No Recoil.
- Mira visual configurável.
- Criação, gerenciamento, importação e exportação de perfis.
- Atalhos de teclado e botões do mouse.
- Editor de scripts Lua, com validação, importação e exportação.
- Atualizações pelo aplicativo, com verificação do manifesto e do arquivo baixado.

## Requisitos

- Windows 10 ou 11 de 64 bits (validado no Windows 11 x64).
- Uma licença válida, comprada no canal oficial.
- Internet para ativar a licença e receber atualizações.
- Permissão de administrador para instalar o driver de entrada.
- As funções de macro atuais são voltadas ao MTA e dependem da janela do jogo em primeiro plano.

## Como comprar

As licenças são vendidas somente no [servidor oficial do Discord](https://discord.gg/8g9PHQnTaC). Depois do pagamento, abra um ticket: a key é entregue lá, junto com o acesso ao canal de download. Licenças vendidas por terceiros não são reconhecidas e podem ser bloqueadas.

## Instalação

Use o **pacote completo** (`distribuir-<versão>.zip`) do canal de download do Discord. A [release oficial](https://github.com/saviodebug/Macro-Yoshi/releases/latest) traz só o executável (`macro-yoshi-<versão>.exe`) e o manifesto assinado `latest.json`, usados pelas atualizações; o driver e a coreconfig vêm apenas no pacote.

1. Extraia o zip numa pasta do seu computador (não rode de dentro do zip).
2. Abra a pasta **DRIVER - INSTALAR**, clique com o botão direito em `install_hiddriver` e escolha **Executar como administrador**.
3. Reinicie o PC depois de instalar o driver (recomendado).
4. **Coreconfig obrigatória:** abra a pasta `CORECONFIG` e substitua a sua `coreconfig` atual pela que vem no pacote.
5. Abra a pasta **MACRO** e execute o **Macro do Yoshi**. Confirme a permissão do Windows.

Já tem o pacote e só saiu uma versão nova? Não precisa baixar tudo de novo: o próprio aplicativo avisa e atualiza (veja [Atualizações](#atualizações)).

## Primeiro uso

1. Na primeira abertura, informe a **key** recebida no ticket (formato `YOSHI-…`).
2. A key é **vinculada a este computador** na ativação. Para trocar de PC (formatação, peça nova), peça a transferência no [suporte](https://discord.gg/8g9PHQnTaC); não crie outra conta nem compartilhe a key.
3. O prazo das licenças por dias começa a contar na ativação.
4. Na aba **MACROS**, recomendamos ativar **Auto Aim**, **Litefoot**, **Mira na tela** e, se quiser, **Corrida**.
5. Na aba **SCRIPTS** fica o **No Recoil**. Basta ativar.
6. No jogo, faça o OBUG clicando no botão de atirar e mirando normalmente. O Macro faz o resto.

Prefere ver? Assista ao [tutorial em vídeo](https://youtu.be/k1Yi3AI_Et0).

## Atualizações

As atualizações oficiais saem nas [Releases](https://github.com/saviodebug/Macro-Yoshi/releases) deste repositório e são anunciadas no canal do Macro no Discord. O aplicativo consulta o manifesto, mostra a versão disponível e, antes de instalar, confere a assinatura, o tamanho e o hash do download.

Versões anteriores à migração para o GitHub podem precisar de uma atualização manual para passar a usar este canal.

## Dados de hardware

Para melhorar a compatibilidade e o suporte, o aplicativo envia ao YOSHI os **modelos** de CPU, GPU, quantidade de RAM e os modelos de mouse e teclado. A partir da versão 2.3.4 o envio vem **ativado por padrão**.

- Não são enviados número de série, MAC, caminhos de dispositivos, nomes de arquivos nem teclas digitadas.
- Os dados ficam vinculados à sua licença e são guardados por até 180 dias.
- Para desativar, abra **Configurações → Hardware e periféricos → Parar e excluir meus dados**. O relatório já enviado é apagado.
- Você também pode pedir a exclusão pelo [suporte](https://discord.gg/8g9PHQnTaC).

## Problemas comuns

| Problema | O que fazer |
|---|---|
| O Windows mostra "O Windows protegeu o computador" | O executável ainda não tem assinatura Authenticode. Clique em **Mais informações → Executar assim mesmo**, depois de conferir que baixou da release oficial. |
| O antivírus bloqueou o arquivo | Baixe de novo só da release oficial ou do canal do Discord e adicione a pasta do Macro às exceções. Nunca use cópias de terceiros. |
| "Key inválida" | Confira se copiou a key inteira, sem espaços. Persistindo, chame o suporte com o ID do pedido. |
| "Key vinculada a outro computador" | Peça a transferência no suporte. |
| Mouse ou teclado não reconhecido | Reinstale o driver como administrador e reinicie o PC. |
| O macro não age no jogo | Confira a coreconfig do pacote e se o jogo está em primeiro plano. |

## Segurança

O atualizador verifica a autenticidade do manifesto com assinatura Ed25519 e a integridade do executável com SHA-256. O executável publicado é compilado; isso não significa criptografia integral nem impede engenharia reversa, que é proibida pela [licença](LICENSE.md).

A verificação automatizada deste repositório (`.github/verify_release.py`, toda semana e a cada release) baixa a release mais recente e confere a assinatura do manifesto, o tamanho, o SHA-256 e a lista de arquivos publicados, sem executar o aplicativo. A chave que aparece nesse script é a chave **pública** de verificação; a chave privada de assinatura não está neste repositório. Nunca publique sua key ou dados pessoais em locais públicos. A equipe nunca pede sua senha do Discord.

## Suporte

Todo o atendimento é feito no **Discord**: [discord.gg/8g9PHQnTaC](https://discord.gg/8g9PHQnTaC). Abra um ticket para compras, entrega de key, troca de PC, dúvidas e problemas. Informe o ID do pedido quando for sobre uma compra.

## Licença

Software proprietário. Todos os direitos reservados. O uso exige licença válida, comprada no canal oficial, e segue a [Licença de Uso](LICENSE.md). Em resumo, é proibido:

- revender, alugar, sublicenciar ou redistribuir o software, os executáveis ou as keys;
- compartilhar a key ou usá-la em mais computadores do que a licença permite;
- fazer engenharia reversa, descompilar, modificar ou criar versões derivadas;
- burlar ativação, validação de licença ou verificações de integridade.

A violação leva ao bloqueio da licença, sem reembolso.

## Avisos

Utilize macros respeitando as regras dos aplicativos, jogos e servidores envolvidos. A disponibilidade de uma função não representa autorização ou aprovação de terceiros, e o uso é de responsabilidade de quem utiliza.
