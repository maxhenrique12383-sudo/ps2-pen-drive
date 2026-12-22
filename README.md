PS2 PEN DRIVE
=============

Programa em HTML para colocar jogos de PS2 em um pen drive, HD externo ou
cartão do MX4SIO, para usar com o OPL (Open PS2 Loader).
Funciona no sistema operacional Windows 11 e Windows 10, 64 bits e 32 bits


COMO USAR
---------
1. Abra o arquivo ps2-pen-drive.html no Google Chrome ou no Microsoft Edge, no PC.
2. Selecione a raiz do dispositivo (ex.: E:\).
3. Escolha o modo de cópia.
4. Adicione os jogos.
5. Clique em "Copiar para o pen drive".


DISPOSITIVOS
------------
- Pen drive
- HD externo
- MX4SIO


MODOS DE CÓPIA
--------------
Opção 1 - Formato OPL (ul.cfg)
  - Divide o jogo em partes de 1 GB e cria o ul.cfg.
  - Funciona em qualquer versão do OPL.
  - Mantém os jogos já instalados no ul.cfg. Também é possível escolher o
    ul.cfg atual manualmente.
  - Se o navegador bloquear a criação do ul.cfg, aparece um botão para salvar
    o arquivo na raiz do dispositivo.

Opção 2 - ZSO (compactado)
  - Converte o jogo para ZSO, que pode ocupar menos espaço.
  - Níveis de compressão: Máxima, Alta e Rápida.
  - Salva nas pastas DVD ou CD.
  - Requer OPL 2125 ou superior.

Opção 3 - Copiar a ISO
  - Copia a ISO sem compactar, mantendo o nome do arquivo (acentos e
    caracteres não permitidos são removidos).
  - Salva nas pastas DVD ou CD.
  - Requer OPL 2125 ou superior.
  - Para jogos com mais de 4 GB, o dispositivo precisa estar em exFAT (marque a
    caixa correspondente) e o OPL precisa ler exFAT.


JOGOS
-----
- Aceita arquivos .iso, .bin e .zip.
- Permite adicionar vários jogos de uma vez.
- Extrai os jogos .iso e .bin que estão dentro de arquivos ZIP (ZIP com senha
  não é suportado).
- Converte BIN bruto (2352 bytes por setor) para ISO durante a cópia.
- Mostra nome, ID, região, tamanho e resultado da verificação.
- Permite editar o nome do jogo, usado nas opções 1 e 2 (até 32 caracteres).
- Permite remover um jogo da lista.


VERIFICAÇÕES
------------
- Confere se a imagem é uma ISO válida e se o tamanho está completo.
- Confere se é um jogo de PS2.
- Lê o arquivo inteiro para encontrar erros de leitura.
- Avisa quando há jogos repetidos que poderiam sobrescrever um ao outro.


CAPAS E ARTES
-------------
- Cria a pasta ART no dispositivo.
- Tenta baixar a capa da frente pela internet quando a opção de copiar arte
  está ativa e nenhuma imagem foi escolhida.
- Permite escolher a capa e as outras artes em cada jogo.
- Permite carregar várias imagens de uma vez, identificadas pelo ID no nome
  (ex.: SLUS_216.78_BG.png).
- Converte outros formatos de imagem para PNG nas artes escolhidas em cada jogo.
- Tipos de arte:
    _COV   Capa (frente)
    _COV2  Capa (verso)
    _ICO   Ícone / disco
    _LAB   Lombada
    _LGO   Logo
    _BG    Fundo
    _SCR   Screenshot 1
    _SCR2  Screenshot 2


ACOMPANHAMENTO
--------------
- Barra de progresso durante a cópia.
- Registro com as mensagens de sucesso, avisos e erros.
