**Ocarina Digital — Do Toque ao Som**

- Antony Brazão / Gabriela Graça - Turma M

Este projeto consiste numa ocarina física impressa em 3D que transforma o toque humano em som digital em tempo real. Com 12 pinos condutores ligados a um sensor capacitivo (MPR121) e a um microcontrolador ESP8266, o instrumento deteta exatamente quais os orifícios que estão tapados e envia essas combinações de dedos para o computador através da porta série. A cada combinação válida corresponde uma nota musical reproduzida no site, unindo a computação física à interação musical digital.

https://www.youtube.com/watch?v=gvVYuLsxJxw - (2:05) - A HORI Electric Ocarina of Time serviu de inspiração sendo ela uma ocarina eletrónica de 12 orifícios com sensores de toque que permite reproduzir melodias e notas do jogo, ideia que adaptámos para a nossa versão física ligada ao site que o Antony tinha criado.

Inputs:
- 12 pinos/elétrodos metálicos (nos orifícios da ocarina 3D): detetam o contacto físico dos dedos do utilizador em cada orifício.
- Sensor capacitivo MPR121 (12 canais): lê a variação de capacitância nos 12 elétrodos e identifica quais os orifícios que estão tapados (1) ou abertos (0).
- Microcontrolador ESP8266 (com base shield): recebe os dados do sensor via protocolo I2C (pinos D2/SDA e D1/SCL), converte o estado dos 12 orifícios numa sequência binária e envia-a pela porta série (USB).

Outputs:
- Comunicação série (USB): envia a linha de texto com a combinação de dedos para o computador.
- Interface visual (sketch p5.js): mostra no ecrã os 12 orifícios da ocarina (a acenderem quando são tapados) e o nome da nota musical correspondente.
- Áudio (p5.sound / colunas do computador): sintetiza e reproduz em tempo real a frequência da nota musical (onda sinusoidal) correspondente à combinação de dedos detetada.

Links: 
- https://github.com/antonybrazao29/Site-da-ocarina---C-digo-Criativo
- https://antonybrazao29.github.io/Site-da-ocarina---C-digo-Criativo/

1. Comunicação I2C sem bibliotecas externas
Para manter o código leve e com controlo total sobre os registos do chip, foram criadas funções auxiliares:
- `mprPresent(addr)`: verifica se o MPR121 responde no endereço I2C indicado.
- `mprWrite(reg, val)`: escreve um byte num registo específico do sensor.
- `mprRead8(reg)` / `mprRead16(reg)`: lê 1 ou 2 bytes de um registo.

2. Inicialização e Calibração (`mprInit`)
No arranque, o sensor passa por um *soft reset* (`0x80` ← `0x63`) e é colocado em modo de paragem (`0x5E` ← `0x00`) para configurar:
- Limiares de toque e solta (Thresholds):
  `TOUCH_THRESHOLD = 12` (quanto mais baixo, mais sensível ao toque).
  `RELEASE_THRESHOLD = 6` (tem de ser inferior ao de toque para evitar oscilações).
- Filtros de linha de base (Baseline): valores padrão que permitem ao sensor adaptar-se gradualmente a pequenas variações do ambiente.
  Debounce e corrente de carga: configurados nos registos `0x5B`, `0x5C` e `0x5D`.
  Autoconfiguração: registos `0x7B`, `0x7D`, `0x7E` e `0x7F` para estabilizar a leitura.
  Ativação dos 12 elétrodos: escrita de `0x8F` no registo `0x5E`.

3. Leitura e Envio de Dados (`loop`)
Em cada ciclo (com um atraso de `20 ms`, ou seja, cerca de 50 leituras por segundo):
- Lê os 16 bits do registo de estado `0x00` e aplica a máscara `0x0FFF` para isolar os 12 primeiros bits (um por elétrodo).
- Converte cada bit em `'1'` (orifício tapado/tocado) ou `'0'` (orifício aberto).
- Envia o resultado pela porta série.

4. Calibração e Diagnóstico (`DEBUG_RAW`)
No topo do código existe a diretiva `#define DEBUG_RAW 0`. Ao alterá-la para `1`, o Serial Monitor (a 9600 baud) passa a mostrar, a cada `100 ms`:
- `filtrado`: valor atual lido em cada um dos 12 elétrodos.
- `base`: valor de referência sem toque (adaptado automaticamente pelo sensor).
- `tocados`: estado final em binário (`1` = tocado, `0` = aberto).

Comparando a diferença entre `base` e `filtrado` com e sem o dedo nos orifícios, foram escolhidos os limiares `TOUCH_THRESHOLD = 12` e `RELEASE_THRESHOLD = 6`. Após a calibração, `DEBUG_RAW` volta a `0` para o site conseguir ler corretamente os dados.

Durante o desenvolvimento do projeto, as principais dificuldades centraram-se na montagem e na cablagem dos 12 fios desde os orifícios da ocarina até ao sensor capacitivo MPR121 e ao microcontrolador ESP8266, exigindo cuidado para garantir ligações fiáveis num espaço reduzido. Na fase de integração com a aplicação, o maior desafio foi garantir que o site respondia com precisão ao toque real dos dedos: nas primeiras iterações ocorriam falsos positivos, com algumas notas a aparecerem como ativas mesmo sem ninguém estar a tocar nos orifícios, problema que foi resolvido através da calibração dos limiares de toque e solta (TOUCH_THRESHOLD e RELEASE_THRESHOLD) com o modo de diagnóstico (DEBUG_RAW). Por fim, na articulação com o (com)FORMA, o projeto cruza diretamente a prototipagem digital e a computação física, transformando uma peça impressa em 3D numa interface funcional capaz de controlar som e gráficos em tempo real no navegador.
Durante o trabalho, foram utilizadas ferramentas de inteligência artificial como apoio técnico e documental, nomeadamente para compreender e estruturar o código de comunicação entre o ESP8266, o sensor capacitivo MPR121 e o navegador.

Ocarina funcional: https://youtube.com/shorts/dwnJbN48ZxE

Imagens circuito: https://drive.google.com/drive/folders/1zOE0FVzcN2XWwK2SeiqYGykYjY0WvbQE?usp=sharing
