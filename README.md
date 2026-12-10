# Ulpiano — instaladores para Windows e macOS

Instaladores do **Ulpiano**, que prepara o dossiê de decisão a partir do PDF dos autos (PJe) e o leva ao Claude para a minuta. Desenvolvido e mantido pelo Juiz do Trabalho Maurício Schmidt Bastos (TRT4).

> ### 📘 [Guia de instalação passo a passo](https://msbastos.github.io/Ulpiano-releases/)
> Abra o guia interativo ao lado do instalador: ele detecta automaticamente se você está no **Windows** ou no **macOS**, mostra cada etapa e tem caixas para marcar o que já foi feito.

- **Windows (10/11 64 bits):** [Ulpiano-Setup.exe](https://github.com/msbastos/Ulpiano-releases/releases/latest/download/Ulpiano-Setup.exe) (cerca de 110 MB; sempre a versão mais recente). SHA-256 em `SHA256SUMS.txt` na [página da release](https://github.com/msbastos/Ulpiano-releases/releases/latest).
- **macOS (Apple Silicon M1–M4):** baixe o arquivo `Ulpiano-*-macOS-arm64.dmg` (cerca de 181 MB) na [página da release mais recente](https://github.com/msbastos/Ulpiano-releases/releases/latest). SHA-256 em `SHA256SUMS-mac.txt`.

Este repositório só distribui as versões liberadas. O desenvolvimento acontece em outro lugar. O programa é software livre (AGPL-3.0); o código-fonte Python segue dentro do próprio instalador, junto do `LICENSE` e dos créditos (`CREDITOS.md`).

---

# Ulpiano — manual de instalação

Este manual é para quem vai instalar o Ulpiano no próprio computador (**Windows** ou **macOS**). Não exige conhecimento de informática: cada etapa é descrita pelo que aparece na tela.

## 1. O que você precisa

- **Computador compatível:**
  - **Windows 10 (versão 1809 ou mais nova) ou 11**, de 64 bits; **ou**
  - **Mac com chip Apple Silicon (M1, M2, M3 ou M4)** — quase todos os Macs a partir de 2020 *(Macs Intel antigos ainda não têm instalador pronto)*.
- Uma **assinatura paga do Claude** (Pro, Max, Team ou Enterprise), com o uso dos seus dados em treinamento desligado.
- **Opcional (leitura mais rápida de páginas digitalizadas):** uma **conta na Mistral** com pagamento por uso e a coleta de dados desligada. O Ulpiano explica como, na hora certa.
- Internet só para baixar o instalador e, se você quiser, o Claude Code.
- **Opcional (busca automática no PJe):** **[Google Chrome](https://www.google.com/chrome/)** instalado com a extensão **[Claude in Chrome](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn)** (Microsoft Edge e Safari não têm suporte oficial à extensão). Sem o Chrome, o Ulpiano funciona normalmente — você só baixa os PDFs do PJe manualmente e os coloca na pasta de processos.
- **Opcional:** uma chave da **TypeSafe**, só se você quiser ligar o classificador auxiliar (Jev), que vem desligado. Ele se liga depois, em **Configurações**, com uma ciência própria; não faz parte da instalação.

**Você não precisa de administrador** e não precisa instalar mais nada: o instalador já traz tudo o que o Ulpiano usa.

## 2. Instalação no Windows

1. **Baixar:** clique em **`Ulpiano-Setup.exe`** (uns 110 MB). Se o navegador avisar que "este arquivo não é baixado com frequência", escolha **Manter**.
2. **Abrir:** dê um duplo clique no arquivo baixado. Se o Windows mostrar **"O Windows protegeu o computador"**, clique em **Mais informações** e, depois, em **Executar assim mesmo** (o aviso aparece porque o instalador ainda não tem assinatura de editor).
3. **Telas do assistente:**
   - **Boas-vindas:** clique em **Avançar**.
   - **Licença:** aceite o resumo da licença (AGPL-3.0).
   - **Aviso de proteção dos dados:** leia com atenção, marque **Li e estou ciente** e avance.
   - **Claude Code:** o Claude Code (ferramenta sem janela própria, diferente do aplicativo visual Claude da Microsoft Store ou `claude.ai/download`) permite pedir minutas automaticamente. Deixe marcado se quiser instalar agora (~2 min, com internet) ou desmarque para configurar depois. Se já estiver instalado, esta tela não aparece.
   - **Atalhos / Pronto para instalar / Instalando / Final:** escolha se quer atalho na Área de Trabalho, clique em **Instalar** e, ao concluir, deixe marcada **Abrir o Ulpiano agora**.

## 3. Instalação no macOS (Apple Silicon)

1. **Baixar:** na [página da release](https://github.com/msbastos/Ulpiano-releases/releases/latest), clique no arquivo **`Ulpiano-*-macOS-arm64.dmg`** (uns 181 MB).
2. **Copiar para Aplicativos:** dê um duplo clique no `.dmg` baixado e arraste o ícone do **Ulpiano** para a pasta **Aplicativos**. Depois, ejete o disco *Ulpiano* no Finder.
3. **Primeira abertura (aviso de segurança do macOS):** abra **Aplicativos** e dê um duplo clique em **Ulpiano**. Como o aplicativo ainda não tem assinatura paga da Apple, na primeira vez o macOS pode avisar que não pôde verificar o desenvolvedor:
   - clique em **OK** (ou **Concluído**);
   - abra **Ajustes do Sistema › Privacidade e Segurança**;
   - role até a seção **Segurança** e clique em **Abrir Mesmo Assim** ao lado de *Ulpiano* (confirme com a senha do Mac ou Touch ID).
4. **Permissões de pasta:** quando o macOS perguntar se o Ulpiano pode acessar *Downloads* ou *Documentos*, clique em **Permitir**.

## 4. Primeiros passos (Windows e macOS)

Ao abrir, o Ulpiano surge numa **janela própria** e conduz os **Primeiros passos**, na ordem:

1. **Gabinete** — o nome e a região, que dão título aos seus Entendimentos.
2. **Pastas** — onde ficam os autos, o acervo e a Pasta do Claude. Com os campos em branco, a tela sugere pastas locais (`Processos_Novos`, `Acervo` e `Claude`; no macOS, fora do iCloud Drive): **Usar estas pastas** cria e preenche; só o **Continuar** grava.
3. **Ciência** — o aviso de proteção dos dados. No Windows já aparece **"Ciência registrada"** (pois foi aceito no instalador); no macOS, leia com atenção, marque **Li e estou ciente** e clique em **Continuar**.
4. **Leitura dos autos** — a chave da Mistral (opcional), testada e guardada com segurança no Gerenciador de Credenciais do Windows ou no Acesso às Chaves (Keychain) do macOS.
5. **Claude** — primeiro o Claude Code: se ainda não instalou, use **Instalar o Claude Code** e entre com a sua assinatura. Depois, envie as cinco skills à sua conta do Claude seguindo o passo a passo guiado: **Abrir a página de Plugins do Claude**, **Mostrar o arquivo** (abre o Explorador no Windows ou o Finder no macOS com o `.skill` selecionado), arrastar para a página do Claude, confirmar a substituição e marcar **Já enviei esta versão**.
6. **Entendimentos** — como você quer as minutas: agora ou depois.
7. **Tudo pronto** — o ciclo de cada processo, em seis passos.

## 5. Se algo der errado

- **Windows — apareceu "Ulpiano - nota para a TI.txt" na Área de Trabalho:** a rede barrou o programa por política de segurança. Envie o arquivo à equipe de TI; ele diz o que liberar.
- **macOS — aviso de desenvolvedor não verificado ou acesso a pastas:** libere em **Ajustes do Sistema › Privacidade e Segurança › Abrir Mesmo Assim** (e, para pastas, em **Privacidade e Segurança › Arquivos e Pastas**).
- **"O Claude Code não pôde ser instalado agora."** O Ulpiano funciona sem ele. Tente de novo em **Primeiros passos › Claude › Instalar o Claude Code**.
- **Precisa de ajuda:** depois dos Primeiros passos, abra **Sobre** e clique em **Gerar pacote de diagnóstico**. O `.zip` sai sem chaves, números de processo ou nome de usuário.

## 6. Atualizar e desinstalar

- **Atualizar:** feche o Ulpiano pelo menu interno (**Fechar › Sair e encerrar o Ulpiano**). No Windows, baixe e execute o novo `Ulpiano-Setup.exe`. No macOS, baixe o novo `.dmg` e arraste o novo **Ulpiano** para **Aplicativos**, escolhendo **Substituir**. Configurações, chaves e Entendimentos são preservados.
- **Desinstalar:** no Windows, use **Configurações › Aplicativos › Ulpiano › Desinstalar** (ou o atalho do menu Iniciar). No macOS, arraste **Ulpiano** da pasta **Aplicativos** para o Lixo (seus dados ficam em `~/Library/Application Support/Ulpiano`, caso queira removê-los também). Suas pastas de processos nunca são apagadas.

## 7. Onde fica cada coisa

| O quê | Windows | macOS |
|---|---|---|
| O programa | `%LOCALAPPDATA%\Programs\Ulpiano` | `/Applications/Ulpiano.app` |
| Configurações, registros e Entendimentos | `%LOCALAPPDATA%\Ulpiano` | `~/Library/Application Support/Ulpiano` |
| As chaves (Mistral e outras) | Gerenciador de Credenciais do Windows | Acesso às Chaves (Keychain) |
| Os processos | pastas escolhidas nos Primeiros passos | pastas escolhidas nos Primeiros passos |
