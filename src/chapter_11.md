# Capítulo 11 - Aprendizagem de Máquina com Flutter

## 📋 Índice

1. [Introdução](#-introdução)
2. [O que é Aprendizagem de Máquina?](#-o-que-é-aprendizagem-de-máquina)
3. [Fundamentos e Arquitetura](#-fundamentos-e-arquitetura)
4. [Passo 1: Configurando o Google Colab](#-passo-1-configurando-o-google-colab)
5. [Passo 2: Preparando o Dataset](#-passo-2-preparando-o-dataset)
6. [Passo 3: Pré-processamento](#-passo-3-pré-processamento)
7. [Passo 4: Data Augmentation](#-passo-4-data-augmentation)
8. [Passo 5: Construindo o Modelo](#-passo-5-construindo-o-modelo)
9. [Passo 6: Treinamento](#-passo-6-treinamento)
10. [Passo 7: Avaliação](#-passo-7-avaliação)
11. [Passo 8: Inferência no Python](#-passo-8-inferência-no-python)
12. [Passo 9: Exportando para TensorFlow Lite](#-passo-9-exportando-para-tensorflow-lite)
13. [Passo 10: Criando o Projeto Flutter](#-passo-10-criando-o-projeto-flutter)
14. [Passo 11: Model](#-passo-11-model)
15. [Passo 12: Service](#-passo-12-service)
16. [Passo 13: ViewModel](#-passo-13-viewmodel)
17. [Passo 14: View](#-passo-14-view)
18. [Passo 15: Main](#-passo-15-main)
19. [Passo 16: Execução e Testes](#-passo-16-execução-e-testes)
20. [Atividade Prática](#-atividade-prática)
21. [Resumo do Capítulo](#-resumo-do-capítulo)
22. [Recursos Adicionais](#-recursos-adicionais)

## 🚀 Introdução

Neste capítulo vamos desenvolver o **SmartVision**, um aplicativo capaz de classificar imagens de **maçãs, bananas e laranjas** usando um modelo de aprendizagem de máquina executado **diretamente no aparelho**, sem depender de uma API externa.

O usuário tira uma foto ou escolhe uma imagem da galeria e vê a categoria prevista, com a pontuação de cada uma das três classes.

O capítulo tem duas partes:

- **Parte I (Python):** ensinamos o computador a reconhecer as frutas (o *treinamento*), medimos se ele aprendeu bem e salvamos o resultado em um arquivo `.tflite`.
- **Parte II (Flutter):** colocamos esse arquivo dentro de um app que usa a câmera e a galeria, organizado com **MVVM** e **Provider** ([Capítulo 4](./chapter_4.md)).

> 💡 **Nunca trabalhou com aprendizagem de máquina?** Sem problema. Leia com calma a seção [O que é Aprendizagem de Máquina?](#-o-que-é-aprendizagem-de-máquina) antes de abrir o Colab: ela explica, sem matemática, todas as ideias usadas no capítulo. Você não precisa entender cada detalhe interno da rede neural para construir o app, assim como não precisa saber como funciona o motor para dirigir um carro.

> 💡 Em sala de aula, o capítulo cabe em dois encontros (4 a 6 horas-aula): no primeiro, dataset, treinamento, avaliação e exportação; no segundo, o app Flutter, a integração e os experimentos.

### Objetivos de aprendizagem

- Compreender aprendizagem supervisionada, treinamento, validação, teste e inferência.
- Organizar um dataset de imagens rotuladas.
- Aplicar *transfer learning* com MobileNetV2 e TensorFlow/Keras.
- Avaliar o modelo com acurácia, *loss* e matriz de confusão.
- Exportar o modelo no formato `.tflite`.
- Integrar câmera, galeria e inferência local ao Flutter.
- Aplicar MVVM e Provider para organizar a aplicação.

### Pré-requisitos

- Noções básicas de Python, Dart, Flutter e Provider. Do Python, basta saber ler variáveis, listas, `for` e funções.
- Uma conta Google para usar o Colab.
- Flutter SDK configurado ([Apêndice A](./appendix_a.md)).
- Um smartphone Android ou emulador com suporte a câmera/galeria.

> 💡 O **treinamento** precisa de internet (ele roda nos servidores do Google); a **inferência** no aplicativo, não.

| Tecnologia | Finalidade |
|------------|------------|
| Google Colab | Ambiente gratuito, no navegador, para rodar Python com GPU |
| TensorFlow / Keras | Biblioteca do Google para criar, treinar e avaliar redes neurais |
| MobileNetV2 | Rede neural pronta, que já "sabe enxergar" formas e texturas |
| TensorFlow Lite / LiteRT | Versão leve do TensorFlow para rodar o modelo no celular |
| Flutter / Dart | Desenvolvimento do aplicativo |
| Provider | Gerenciamento de estado do aplicativo |

## 🤖 O que é Aprendizagem de Máquina?

### Programar regras × aprender com exemplos

Na programação tradicional, **nós** escrevemos as regras:

```dart
if (cor == 'amarela' && formato == 'alongado') return 'banana';
```

Funciona para casos simples, mas tente escrever regras para reconhecer uma banana em **qualquer** foto: verde ou madura, inteira ou cortada, de lado ou de frente, no sol ou na sombra. As regras se multiplicam e sempre aparece um caso que elas não cobrem.

Na **aprendizagem de máquina** (*machine learning*, ML), invertemos o processo: em vez de escrever as regras, mostramos ao computador **muitos exemplos já respondidos** ("esta foto é banana", "esta é laranja") e um algoritmo descobre sozinho os padrões que separam uma classe da outra.

```text
Programação tradicional:   regras + dados        ──► respostas
Aprendizagem de máquina:   dados + respostas     ──► regras (o modelo)
```

É parecido com ensinar uma criança: ninguém explica a ela a "definição formal" de banana. Mostramos várias bananas, dizemos o nome, e ela aprende a reconhecer bananas que nunca viu.

### Aprendizagem supervisionada

Quando cada exemplo vem acompanhado da resposta certa (o **rótulo**), chamamos de **aprendizagem supervisionada**: há um "professor" (os rótulos) corrigindo o aluno (o modelo). É o tipo usado neste capítulo. Nosso problema é de **classificação**: a resposta é uma entre categorias fixas (banana, laranja ou maçã).

### O que é um modelo?

Um **modelo** é, na prática, uma grande função matemática:

```text
           ┌─────────────────────────────┐
 foto ───► │  modelo (milhões de números │ ───► banana: 0.91
           │  ajustáveis, os "pesos")    │      laranja: 0.06
           └─────────────────────────────┘      maçã:    0.03
```

Ela recebe os números que formam a imagem e devolve uma pontuação para cada classe. O comportamento dessa função depende de milhões de números internos chamados **pesos** (ou **parâmetros**). No começo, os pesos são aleatórios e o modelo "chuta". **Treinar** é ajustar esses pesos até o modelo acertar.

### Como o treinamento funciona

O treinamento é um ciclo repetido milhares de vezes:

```text
 1. O modelo olha um grupo de fotos e dá seu palpite
 2. Comparamos o palpite com o rótulo correto e medimos o erro (a "loss")
 3. Um algoritmo (o "otimizador") ajusta levemente os pesos para errar menos
 4. Volta ao passo 1 com outras fotos
```

Cada ajuste é pequeno. É como afinar um violão girando as tarraxas um pouco de cada vez, ouvindo o resultado e corrigindo de novo.

### Redes neurais e visão computacional

O tipo de modelo que usaremos é uma **rede neural**: uma sequência de **camadas**, em que cada camada transforma o que recebeu e passa o resultado para a próxima. Em imagens, as primeiras camadas aprendem a detectar coisas simples (bordas, cores, linhas); as seguintes combinam essas peças em formas e texturas (curvas, cascas, manchas); as últimas reconhecem objetos inteiros.

```text
pixels ─► bordas e cores ─► formas e texturas ─► partes de objetos ─► "é uma banana"
```

### Transfer learning: não começar do zero

Treinar uma rede de visão do zero exige milhões de imagens e dias de computação. A saída é o **transfer learning** (aprendizagem por transferência): pegamos uma rede que **já foi treinada** com milhões de fotos de mil categorias diferentes (o conjunto **ImageNet**) e reaproveitamos o que ela já sabe sobre "como enxergar". Só treinamos uma pequena parte nova, no final, que aprende a separar as **nossas** três frutas.

É como contratar um fotógrafo experiente para separar fotos de frutas: ele já sabe distinguir cores, formas e texturas; só precisa aprender os nomes das categorias que você quer. Por isso conseguimos bons resultados com apenas algumas centenas de imagens e poucos minutos de treino.

### Treino, validação e teste: exercícios, simulado e prova

Para saber se o modelo realmente aprendeu, dividimos as imagens em três grupos que **nunca se misturam**:

| Conjunto | Analogia | Para que serve |
|----------|----------|----------------|
| **Treino** (~70%) | Lista de exercícios | O modelo estuda e ajusta os pesos com essas imagens |
| **Validação** (~15%) | Simulado | Acompanhamos o desempenho durante o estudo e decidimos quando parar |
| **Teste** (~15%) | Prova final | Medimos a nota real, uma única vez, no final |

Se usássemos as mesmas fotos para estudar e para a prova, o modelo poderia tirar nota máxima só por ter **decorado** as respostas.

### Overfitting: decorar em vez de aprender

**Overfitting** (sobreajuste) é exatamente isso: o modelo vai muito bem nas imagens de treino, mas mal em imagens novas. Ele decorou detalhes irrelevantes (por exemplo, "toda foto com fundo azul é laranja") em vez de aprender o que realmente caracteriza cada fruta. Grande parte das técnicas deste capítulo (dados variados, data augmentation, dropout, early stopping) existe para combater o overfitting.

### Inferência: usar o que foi aprendido

Depois de treinado, o modelo é **congelado** e passa a ser usado para responder sobre imagens novas. Esse uso é a **inferência** (ou predição). Treinar é caro e acontece uma vez, no computador; a inferência é rápida e acontece toda vez que o usuário tira uma foto, no celular.

### Por que rodar no celular?

| Vantagem | Explicação |
|----------|------------|
| Funciona offline | Não depende de internet nem de servidor |
| Privacidade | A foto do usuário nunca sai do aparelho |
| Rapidez | Não há tempo de envio e resposta pela rede |
| Custo zero de servidor | O processamento é feito pelo próprio aparelho |

A limitação é que o modelo precisa ser **pequeno e leve**, por isso usamos a MobileNetV2 (feita para celulares) e o formato TensorFlow Lite.

## 🧠 Fundamentos e Arquitetura

Use esta tabela como um resumo para consultar durante o capítulo:

| Conceito | Definição |
|----------|-----------|
| Dataset | Conjunto de exemplos usados no aprendizado (nossas fotos de frutas) |
| Classe | Categoria associada a cada imagem (banana, laranja, maçã) |
| Rótulo | A resposta correta de um exemplo; aqui, o nome da pasta da imagem |
| Pesos | Números internos do modelo que são ajustados no treinamento |
| Treinamento | Ajuste dos pesos do modelo a partir dos exemplos |
| Validação | Acompanhamento do desempenho durante o treinamento |
| Teste | Avaliação final com dados não usados no ajuste |
| Inferência | Predição a partir de dados novos |
| Transfer learning | Reutilização do conhecimento de uma rede pré-treinada |
| Overfitting | Bom desempenho no treino, mas baixa generalização |
| Generalização | Capacidade de acertar em imagens que o modelo nunca viu |
| Época | Uma passagem completa por todas as imagens de treino |
| Batch | Grupo de exemplos processados juntos em uma etapa |
| Loss | Número que mede o tamanho do erro; quanto menor, melhor |
| Acurácia | Porcentagem de acertos |

O fluxo completo do projeto:

```text
Dataset de frutas
      │
      ▼
Pré-processamento ──► Treinamento (MobileNetV2) ──► Avaliação
                                                       │
                                                       ▼
                                          model.tflite + labels.txt
                                                       │
Câmera ou galeria ──────────────────────► Aplicativo Flutter
                                                       │
                                                       ▼
                                        Inferência local ──► Predições
```

Repare que existem dois "mundos": tudo acima de `model.tflite` acontece **uma vez**, no Colab; tudo abaixo acontece **no celular**, toda vez que o usuário usa o app. A ponte entre eles são apenas dois arquivos: o modelo (`model.tflite`) e a lista de nomes das classes (`labels.txt`).

---

# Parte I — Treinamento com Python

## 🐍 Passo 1: Configurando o Google Colab

### O que é o Colab?

O **Google Colab** é um ambiente gratuito que roda Python no navegador, em um computador do Google. Você não precisa instalar nada. O arquivo de trabalho é um **notebook** (`.ipynb`): uma página dividida em **células**, cada uma com um trecho de código que você executa separadamente (botão ▶ ou `Shift + Enter`). O resultado aparece logo abaixo da célula, e as variáveis criadas em uma célula continuam disponíveis nas próximas.

### Por que usar GPU?

Treinar uma rede neural envolve milhões de multiplicações. A **GPU** (placa de vídeo) faz milhares delas em paralelo, e o treinamento fica muitas vezes mais rápido do que na CPU. O Colab oferece GPU gratuitamente, com limite de uso.

### Mãos à obra

Acesse [colab.research.google.com](https://colab.research.google.com/) e crie um notebook chamado `SmartVision_Training.ipynb`. Em **Ambiente de execução → Alterar tipo de ambiente de execução**, selecione **GPU**, se disponível.

Cada bloco Python a seguir deve ser executado em uma célula, **na ordem apresentada**.

```python
import tensorflow as tf
import numpy as np
import matplotlib.pyplot as plt
from pathlib import Path

print('TensorFlow:', tf.__version__)
print('GPUs:', tf.config.list_physical_devices('GPU'))
tf.keras.utils.set_random_seed(42)
```

### Entendendo o código

- **`tensorflow`** (apelidado de `tf`): a biblioteca de aprendizagem de máquina. O **Keras** (`tf.keras`) é a parte dela que oferece blocos prontos para montar redes neurais.
- **`numpy`** (`np`): biblioteca para trabalhar com listas grandes de números (vetores e matrizes) de forma eficiente.
- **`matplotlib.pyplot`** (`plt`): desenha gráficos e exibe imagens.
- **`Path`**: facilita trabalhar com caminhos de pastas e arquivos.
- **`list_physical_devices('GPU')`**: se aparecer uma lista vazia `[]`, a GPU não está ativa. O código funciona mesmo assim, só que mais devagar.
- **`set_random_seed(42)`**: várias etapas usam números aleatórios (pesos iniciais, embaralhamento). Fixar a "semente" faz os sorteios se repetirem, então quem executar o notebook de novo obtém resultados parecidos. O número 42 é só uma convenção.

> ⚠️ Se o Colab ficar muito tempo parado, ele desliga o ambiente e **apaga as variáveis e os arquivos enviados**. Nesse caso, execute de novo todas as células desde o início (**Ambiente de execução → Executar tudo**).

## 🍎 Passo 2: Preparando o Dataset

### Por que o dataset é tão importante?

O modelo só sabe o que os exemplos mostraram a ele. Se todas as bananas do dataset estiverem em um prato branco, o modelo pode aprender que "prato branco = banana". A regra de ouro é: **os dados de treino devem se parecer com as fotos que o app vai receber de verdade**. Um dataset variado e bem rotulado vale mais do que qualquer ajuste no código.

### Organizando as imagens

Use fotos próprias ou imagens do [Fruits-360](https://github.com/fruits-360/fruits-360-100x100). Prepare pelo menos **100 imagens variadas por classe**, de preferência 200 ou mais, e organize as categorias com os nomes abaixo:

```text
dataset/
├── banana/
│   ├── banana01.jpg
│   └── banana02.jpg
├── laranja/
│   ├── laranja01.jpg
│   └── laranja02.jpg
└── maca/
    ├── maca01.jpg
    └── maca02.jpg
```

O **nome da pasta é o rótulo**: toda imagem dentro de `banana/` será ensinada ao modelo como "banana". Uma foto colocada na pasta errada ensina algo errado, então confira as pastas com atenção. Use nomes sem acento e sem espaço (`maca`, não `maçã`) para evitar problemas de codificação.

Compacte a pasta `dataset` em `dataset.zip`, **preservando a pasta raiz** dentro do ZIP (ao abrir o ZIP, deve aparecer a pasta `dataset`, e não diretamente as três subpastas).

> 💡 **Dicas para um bom dataset:** fotografe frutas diferentes (não a mesma banana 100 vezes), em fundos, ângulos, distâncias e iluminações variados. Mantenha as classes com quantidades parecidas de imagens: se houver 500 bananas e 50 laranjas, o modelo tende a "chutar banana".

> ⚠️ **Cuidado com o vazamento de dados.** Imagens quase idênticas (por exemplo, fotos em sequência do mesmo objeto) **não** devem cair uma no treino e outra no teste: seria como a prova ter as mesmas questões da lista de exercícios, e a acurácia pareceria melhor do que é. O exemplo abaixo pressupõe imagens independentes; se houver sequências, separe por exemplar físico ou sessão antes de dividir os dados.

### Upload e extração

Agora enviamos o ZIP para o Colab e o descompactamos.

```python
from google.colab import files
import zipfile

files.upload()  # selecione dataset.zip

with zipfile.ZipFile('dataset.zip') as z:
    z.extractall('/content')

dataset_dir = Path('/content/dataset')
assert dataset_dir.is_dir(), 'Verifique a estrutura do ZIP.'
```

- **`files.upload()`** abre um botão para escolher o arquivo no seu computador.
- **`extractall('/content')`** descompacta tudo na pasta `/content`, a pasta de trabalho do Colab.
- **`assert`** verifica uma condição e para o notebook com a mensagem indicada se ela for falsa. Aqui, garante que a pasta `dataset` existe; se der erro, provavelmente o ZIP não contém a pasta raiz.

> 💡 Para datasets grandes, o upload pode ser lento. Uma alternativa é colocar o ZIP no Google Drive e montá-lo no Colab (`from google.colab import drive; drive.mount('/content/drive')`).

### Leitura dos arquivos

O próximo passo monta duas listas paralelas: o **caminho** de cada imagem e o **rótulo** correspondente.

```python
class_names = ['banana', 'laranja', 'maca']
caminhos, rotulos = [], []

for indice, classe in enumerate(class_names):
    pasta = dataset_dir / classe
    imagens = sorted(p for p in pasta.iterdir()
                     if p.suffix.lower() in ('.jpg', '.jpeg', '.png'))
    print(classe, len(imagens))
    assert len(imagens) >= 10, f'Poucas imagens: {classe}'
    caminhos.extend(str(p) for p in imagens)
    rotulos.extend([indice] * len(imagens))
```

- Modelos trabalham com **números**, não com texto. Por isso cada classe vira um número, de acordo com sua posição em `class_names`: `banana = 0`, `laranja = 1`, `maca = 2`.
- **`enumerate`** percorre a lista devolvendo a posição e o valor: `(0, 'banana')`, `(1, 'laranja')`, `(2, 'maca')`.
- O filtro com **`suffix`** ignora arquivos que não são imagens (como o `.DS_Store` do macOS).
- **`[indice] * len(imagens)`** cria uma lista com o mesmo número repetido, um para cada imagem da pasta.

Ao final, teremos algo assim:

```text
caminhos = ['/content/dataset/banana/banana01.jpg', ..., '/content/dataset/maca/maca99.jpg']
rotulos  = [0,                                     ..., 2]
```

> ⚠️ **Guarde a ordem de `class_names`.** É ela que define o significado de cada número. O app Flutter precisará exatamente da mesma ordem (Passo 9).

### Separação estratificada

Agora dividimos as imagens nos três conjuntos (treino, validação e teste). Para 600 imagens, a divisão de exemplo é 420 para treinamento (70%), 90 para validação (15%) e 90 para teste (15%).

```python
from sklearn.model_selection import train_test_split

X_train, X_temp, y_train, y_temp = train_test_split(
    caminhos, rotulos, test_size=0.30,
    random_state=42, stratify=rotulos)

X_val, X_test, y_val, y_test = train_test_split(
    X_temp, y_temp, test_size=0.50,
    random_state=42, stratify=y_temp)

print('Treino:', len(X_train))
print('Validação:', len(X_val))
print('Teste:', len(X_test))
print('Classes:', class_names)
```

- Por convenção, **`X`** são as entradas (os caminhos das imagens) e **`y`** são as respostas (os rótulos).
- A divisão é feita em duas etapas: primeiro separamos 70% para treino e 30% "temporário"; depois dividimos esse temporário ao meio, gerando validação e teste.
- **`random_state=42`** faz o sorteio ser sempre o mesmo.
- **`stratify`** (estratificar) garante que **cada conjunto tenha a mesma proporção de classes** do dataset completo. Sem isso, o sorteio poderia, por azar, colocar quase todas as laranjas no treino e nenhuma no teste.

## 🖼 Passo 3: Pré-processamento

### Como o computador "vê" uma imagem

Para o computador, uma imagem colorida é uma **tabela de números**. Cada ponto da imagem (pixel) tem três valores, um para cada canal de cor: **R**ed (vermelho), **G**reen (verde) e **B**lue (azul), cada um de 0 a 255.

```text
Pixel amarelo  →  [255, 220,  50]   (muito vermelho, muito verde, pouco azul)
Pixel preto    →  [  0,   0,   0]
Pixel branco   →  [255, 255, 255]
```

Uma imagem de 224 × 224 pixels é, portanto, um bloco de **224 × 224 × 3 = 150.528 números**. Esse bloco de números com várias dimensões é chamado de **tensor** (daí o nome *Tensor*Flow).

### Por que redimensionar?

As fotos chegam com tamanhos variados (4000 × 3000, 800 × 600...), mas a rede neural tem um número fixo de entradas. A MobileNetV2 foi projetada para imagens de **224 × 224**, então todas as fotos são redimensionadas para esse tamanho.

Quando processamos **uma única imagem**, o tensor tem formato `[1, 224, 224, 3]`: o primeiro número indica quantas imagens há no grupo (o *batch*). Os valores ficam no tipo `float32` (número decimal), entre 0 e 255. A conversão para a escala que a MobileNetV2 espera será feita **dentro do próprio modelo** (Passo 5), o que simplifica o código do app.

### Montando o pipeline de dados

```python
IMG_SIZE = (224, 224)
BATCH_SIZE = 32

def processar_imagem(caminho, rotulo):
    imagem = tf.io.read_file(caminho)
    imagem = tf.io.decode_image(imagem, channels=3,
                                expand_animations=False)
    imagem.set_shape([None, None, 3])
    imagem = tf.image.resize(imagem, IMG_SIZE)
    return imagem, rotulo

def criar_dataset(caminhos, rotulos, treino=False):
    ds = tf.data.Dataset.from_tensor_slices((caminhos, rotulos))
    if treino:
        ds = ds.shuffle(len(caminhos), seed=42)
    ds = ds.map(processar_imagem, num_parallel_calls=tf.data.AUTOTUNE)
    return ds.batch(BATCH_SIZE).prefetch(tf.data.AUTOTUNE)

train_dataset = criar_dataset(X_train, y_train, treino=True)
val_dataset = criar_dataset(X_val, y_val)
test_dataset = criar_dataset(X_test, y_test)
```

### Entendendo o código

A função **`processar_imagem`** transforma um caminho de arquivo em um tensor pronto para o modelo:

1. **`read_file`** lê os bytes do arquivo (ainda compactado como JPG/PNG).
2. **`decode_image`** descompacta esses bytes em pixels. `channels=3` força RGB (descarta transparência de PNG e converte imagens em tons de cinza); `expand_animations=False` pega só o primeiro quadro de um GIF.
3. **`set_shape`** informa ao TensorFlow que a imagem terá 3 canais (a altura e a largura ainda são desconhecidas: `None`).
4. **`resize`** redimensiona para 224 × 224.

A função **`criar_dataset`** monta uma "linha de produção" (um *pipeline*) com o `tf.data`, que carrega as imagens aos poucos, conforme o treino precisa, em vez de colocar todas na memória de uma vez:

| Etapa | O que faz | Por quê |
|-------|-----------|---------|
| `from_tensor_slices` | Cria o dataset a partir das listas de caminhos e rótulos | Ponto de partida |
| `shuffle` | Embaralha a ordem (só no treino) | Se o modelo visse 140 bananas seguidas, depois 140 laranjas, aprenderia de forma desequilibrada |
| `map` | Aplica `processar_imagem` a cada item | Transforma caminhos em tensores; `AUTOTUNE` processa várias imagens em paralelo |
| `batch` | Agrupa de 32 em 32 | O modelo aprende com um grupo por vez: mais rápido e mais estável que uma imagem por vez |
| `prefetch` | Prepara o próximo grupo enquanto o atual é processado | Evita que a GPU fique parada esperando o disco |

Validação e teste **não** são embaralhados: não há necessidade, e manter a ordem facilita comparar as predições com `y_test` no Passo 7.

### Visualizando as imagens

Antes de treinar, sempre confira se as imagens e os rótulos estão corretos. Este código mostra 9 imagens do primeiro batch de treino com o rótulo de cada uma:

```python
plt.figure(figsize=(10, 10))
for imagens, labels in train_dataset.take(1):
    for i in range(min(9, len(imagens))):
        plt.subplot(3, 3, i + 1)
        plt.imshow(imagens[i].numpy().astype('uint8'))
        plt.title(class_names[int(labels[i])])
        plt.axis('off')
plt.show()
```

- **`take(1)`** pega só o primeiro batch (32 imagens).
- **`subplot(3, 3, i + 1)`** organiza as imagens em uma grade 3 × 3.
- **`astype('uint8')`** converte os valores para inteiros de 0 a 255, o formato que o `imshow` espera para exibir as cores corretamente.

> 💡 Se aparecer uma laranja com o título "banana", há um problema nas pastas do dataset. Corrija antes de continuar: o modelo aprenderia o erro.

## 🔄 Passo 4: Data Augmentation

### A ideia

*Data augmentation* (aumento de dados) cria **variações artificiais** das imagens durante o treino: a mesma foto aparece um pouco girada, espelhada, aproximada ou com outro contraste a cada época. Para o modelo, é como se tivéssemos muito mais fotos diferentes.

Isso ensina ao modelo que uma banana **continua sendo banana** se estiver de cabeça para baixo ou com menos luz, e reduz o risco de ele decorar detalhes de cada foto (overfitting).

```python
data_augmentation = tf.keras.Sequential([
    tf.keras.layers.RandomFlip('horizontal'),
    tf.keras.layers.RandomRotation(0.15),
    tf.keras.layers.RandomZoom(0.15),
    tf.keras.layers.RandomContrast(0.15),
], name='augmentation')
```

| Camada | Efeito |
|--------|--------|
| `RandomFlip('horizontal')` | Espelha a imagem (esquerda ↔ direita) aleatoriamente |
| `RandomRotation(0.15)` | Gira até 15% de uma volta completa (cerca de 54°) para cada lado |
| `RandomZoom(0.15)` | Aproxima ou afasta até 15% |
| `RandomContrast(0.15)` | Aumenta ou diminui o contraste até 15% |

- **`Sequential`** agrupa camadas que são aplicadas uma depois da outra, em sequência.
- As transformações são sorteadas de novo a cada vez que a imagem passa pelo modelo.

> 💡 Escolha transformações que **façam sentido** para o problema. Espelhar uma fruta não muda o que ela é; já em um app que lê placas de trânsito, espelhar uma seta "vire à direita" transformaria a imagem em outra classe.

As camadas de augmentation **só funcionam durante o treino**. Na validação, no teste e na inferência, o Keras as desliga automaticamente e a imagem passa intacta, porque queremos avaliar e usar o modelo com a foto real.

## 🏗 Passo 5: Construindo o Modelo

### A estratégia

Vamos montar o modelo em duas partes, como explicado em [transfer learning](#transfer-learning-não-começar-do-zero):

```text
            ┌──────────────────────────────┐   ┌──────────────────────────┐
 imagem ──► │ MobileNetV2 (já treinada,    │──►│ Classificador novo       │──► 3 pontuações
            │ congelada): extrai           │   │ (treinado por nós):      │
            │ características da imagem    │   │ decide qual é a fruta    │
            └──────────────────────────────┘   └──────────────────────────┘
```

A **MobileNetV2** é uma rede leve, criada pelo Google para rodar em celulares, e pré-treinada no ImageNet (mais de um milhão de fotos de mil categorias). Ela funciona como um "extrator de características": transforma a foto em uma lista de números que descreve o que há nela (cores, texturas, formas). Nós **congelamos** seus pesos, ou seja, eles não mudam durante o treino, e treinamos apenas o classificador novo no final.

```python
base_model = tf.keras.applications.MobileNetV2(
    input_shape=(224, 224, 3),
    include_top=False,
    weights='imagenet')
base_model.trainable = False

inputs = tf.keras.Input(shape=(224, 224, 3))
x = data_augmentation(inputs)
x = tf.keras.layers.Rescaling(1.0 / 127.5, offset=-1)(x)
x = base_model(x, training=False)
x = tf.keras.layers.GlobalAveragePooling2D()(x)
x = tf.keras.layers.Dropout(0.2)(x)
outputs = tf.keras.layers.Dense(len(class_names), activation='softmax')(x)
model = tf.keras.Model(inputs, outputs)
model.summary()
```

### Entendendo o código

- **`weights='imagenet'`** baixa os pesos já treinados (na primeira execução aparece um download de alguns MB).
- **`include_top=False`** remove a última parte original da MobileNetV2, que classificava as **mil** categorias do ImageNet. No lugar dela, colocaremos a nossa, com três classes.
- **`trainable = False`** congela a rede base: o treino não altera os pesos dela.
- O modelo é montado como uma "corrente": cada linha pega o resultado anterior (`x`), passa por uma camada e guarda o novo resultado em `x`. Esse estilo é chamado de **API funcional** do Keras.
- **`training=False`** na base mantém algumas camadas internas dela (de normalização) em modo de uso, sem se ajustarem aos nossos poucos dados.
- **`tf.keras.Model(inputs, outputs)`** junta tudo em um único modelo, da entrada até a saída.

### O papel de cada camada

| Camada | Função | Em palavras simples |
|--------|--------|---------------------|
| Input | Recebe a imagem RGB 224 × 224 | A "porta de entrada" |
| Augmentation | Aplica transformações no treino | Cria variações da foto (Passo 4) |
| Rescaling | Converte os valores de [0, 255] para [-1, 1] | Coloca os números na escala que a MobileNetV2 aprendeu a usar |
| MobileNetV2 | Extrai características | Descreve a foto com 1.280 "mapas" de características |
| GlobalAveragePooling2D | Resume os mapas de características | Tira a média de cada mapa, gerando uma lista de 1.280 números |
| Dropout | Regularização | Durante o treino, desliga 20% dessas informações aleatoriamente |
| Dense + Softmax | Produz uma pontuação por classe | Combina os 1.280 números e decide entre as 3 frutas |

Alguns detalhes que costumam gerar dúvida:

- **Rescaling:** a fórmula é `valor / 127.5 - 1`. Assim, `0 → -1`, `127.5 → 0` e `255 → 1`. Como essa conversão está **dentro do modelo**, o app Flutter pode enviar os pixels de 0 a 255 sem fazer conta nenhuma.
- **Dropout:** desligar partes aleatórias força o modelo a não depender de um único detalhe, como um time que treina sem seu melhor jogador para que todos aprendam a jogar. Só age durante o treino.
- **Dense:** é uma camada em que cada uma das 3 saídas é calculada a partir de todos os 1.280 números de entrada, cada um multiplicado por um peso. São esses ~3.800 pesos (1.280 × 3 + 3) que o treinamento vai ajustar.

### Softmax: de números soltos a pontuações

A camada Dense produz três números quaisquer, chamados **logits** (por exemplo, `2.1`, `-0.3` e `0.4`). A função **softmax** transforma esses números em valores entre 0 e 1 **cuja soma é 1**:

```text
logits:   banana  2.1    laranja -0.3    maçã  0.4
softmax:  banana  0.79   laranja  0.07   maçã  0.14   (soma = 1.00)
```

A classe com maior pontuação é a predição (aqui, banana, com 79%).

> ⚠️ A pontuação mostra **quão "segura" a rede está**, não a chance real de estar certa. Como a soma é sempre 1, a rede é obrigada a distribuir 100% entre as três classes, **mesmo diante de uma foto de um gato**. Voltaremos a isso no Passo 14.

### Lendo o `model.summary()`

O resumo lista as camadas e, no final, o número de parâmetros. Repare na diferença entre:

- **Trainable params:** pesos que serão ajustados (poucos milhares, só os da camada Dense).
- **Non-trainable params:** pesos congelados da MobileNetV2 (mais de 2 milhões).

Treinar poucos milhares de pesos em vez de milhões é o que torna o transfer learning rápido e viável com um dataset pequeno.

## 🏋️ Passo 6: Treinamento

### Configurando como o modelo aprende

Antes de treinar, o método `compile` define **como** o modelo vai aprender: qual erro medir, como corrigir os pesos e quais números exibir.

```python
model.compile(
    optimizer=tf.keras.optimizers.Adam(learning_rate=0.001),
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy'])

early_stopping = tf.keras.callbacks.EarlyStopping(
    monitor='val_loss', patience=3, restore_best_weights=True)

history = model.fit(train_dataset,
    validation_data=val_dataset,
    epochs=15,
    callbacks=[early_stopping])
```

### Entendendo o código

**`loss` (função de perda):** mede o tamanho do erro do modelo. A `sparse_categorical_crossentropy` é a escolha padrão para classificação com rótulos numéricos (0, 1, 2). Intuitivamente:

| Situação (a foto é uma banana) | Pontuação dada a "banana" | Loss |
|--------------------------------|---------------------------|------|
| Acertou com confiança | 0.95 | baixa (≈ 0,05) |
| Acertou, mas em dúvida | 0.50 | média (≈ 0,69) |
| Errou com confiança | 0.05 | alta (≈ 3,0) |

Ou seja, a loss pune muito errar "com certeza". O objetivo do treino é fazer esse número **diminuir**.

**`optimizer` (otimizador):** é o algoritmo que, a cada batch, ajusta os pesos na direção que reduz a loss. O **Adam** é um otimizador popular, que funciona bem sem muitos ajustes. A **`learning_rate`** (taxa de aprendizagem) define o tamanho de cada ajuste: alta demais, o modelo "pula" a melhor solução; baixa demais, demora muito para aprender. `0.001` é um bom valor inicial.

**`metrics=['accuracy']`:** além da loss, exibe a **acurácia** (porcentagem de acertos), que é mais fácil de interpretar.

**`fit` (treinar):** executa o ciclo de treinamento.

- **`epochs=15`:** no máximo 15 **épocas**. Uma época é uma passagem por **todas** as imagens de treino. Com 420 imagens e batches de 32, cada época tem 14 etapas (420 ÷ 32 ≈ 13,1, arredondado para cima), e os pesos são ajustados 14 vezes.
- **`validation_data`:** ao final de cada época, o modelo é avaliado nas imagens de validação, que ele **não** usa para aprender.
- **`history`:** guarda a loss e a acurácia de cada época, para fazer gráficos no Passo 7.

**`EarlyStopping` (parada antecipada):** é um "vigia" que observa a loss de validação (`val_loss`). Se ela não melhorar por **3** épocas seguidas (`patience=3`), o treino é interrompido, e `restore_best_weights=True` devolve ao modelo os pesos da **melhor** época. Isso evita treinar demais e cair no overfitting.

> 💡 O número de épocas é um **limite**, não uma garantia de que todas serão executadas.

### Lendo a saída do treinamento

Durante o `fit`, o Colab mostra uma linha por época, parecida com esta (valores ilustrativos):

```text
Epoch 1/15
14/14 ━━━━━━━━━━━━━━━━━━━━ 12s  accuracy: 0.6810 - loss: 0.7932 - val_accuracy: 0.9111 - val_loss: 0.3215
Epoch 2/15
14/14 ━━━━━━━━━━━━━━━━━━━━  4s  accuracy: 0.9071 - loss: 0.3120 - val_accuracy: 0.9556 - val_loss: 0.1873
...
```

- **`14/14`:** etapas (batches) concluídas na época.
- **`accuracy` / `loss`:** desempenho nas imagens de **treino**.
- **`val_accuracy` / `val_loss`:** desempenho nas imagens de **validação**, o número que mais importa, pois indica como o modelo se sai com imagens que não usou para aprender.

O esperado é a loss cair e a acurácia subir ao longo das épocas. A primeira época costuma ser mais lenta, porque o TensorFlow prepara o processamento.

## 📊 Passo 7: Avaliação

Um modelo treinado não é necessariamente um **bom** modelo. Nesta etapa, respondemos a três perguntas: ele aprendeu de forma saudável? Qual a nota real? Em que ele erra?

### Curvas de aprendizado

```python
plt.figure(figsize=(12, 4))
for i, metrica in enumerate(['accuracy', 'loss'], 1):
    plt.subplot(1, 2, i)
    plt.plot(history.history[metrica], label='Treino')
    plt.plot(history.history['val_' + metrica], label='Validação')
    plt.xlabel('Épocas')
    plt.title(metrica)
    plt.legend()
plt.tight_layout()
plt.show()
```

O código desenha dois gráficos lado a lado (acurácia e loss), cada um com uma linha para treino e outra para validação. Veja como interpretá-los:

| O que você vê | Diagnóstico | O que fazer |
|---------------|-------------|-------------|
| Treino e validação melhoram juntos e terminam próximos | ✅ Aprendizado saudável | Seguir em frente |
| Treino continua melhorando, validação para ou piora | ⚠️ **Overfitting**: o modelo está decorando | Mais dados, mais variedade, mais augmentation |
| Treino e validação ruins (acurácia baixa) | ⚠️ **Underfitting**: o modelo não aprendeu | Verificar rótulos, treinar mais épocas, revisar o dataset |
| Validação muito melhor que treino | Normal no início com dropout e augmentation, que deixam o treino mais "difícil" | Nada, se o resto estiver bem |

### Teste final

Agora a "prova final", com imagens que o modelo **nunca** usou, nem para aprender nem para decidir quando parar:

```python
loss, accuracy = model.evaluate(test_dataset)
print(f'Loss: {loss:.4f}')
print(f'Acurácia de teste: {accuracy * 100:.2f}%')
```

Essa é a nota que deve ser relatada. Em um dataset simples e bem feito como o deste capítulo, é comum ver acurácias acima de 90%. Desconfie de 100% em um dataset pequeno: pode indicar imagens repetidas entre treino e teste (vazamento de dados).

### Matriz de confusão

A acurácia diz **quanto** o modelo erra, mas não **onde**. A matriz de confusão mostra isso.

```python
from sklearn.metrics import (confusion_matrix,
    ConfusionMatrixDisplay, classification_report)

probabilidades = model.predict(test_dataset)
y_pred = np.argmax(probabilidades, axis=1)
indices = list(range(len(class_names)))
cm = confusion_matrix(y_test, y_pred, labels=indices)
ConfusionMatrixDisplay(cm, display_labels=class_names).plot(cmap='Blues')
plt.show()
print(classification_report(y_test, y_pred, labels=indices,
    target_names=class_names, zero_division=0))
```

- **`model.predict`** devolve as três pontuações de cada imagem de teste.
- **`np.argmax(..., axis=1)`** pega, para cada imagem, a **posição** da maior pontuação, ou seja, a classe prevista (0, 1 ou 2).
- **`confusion_matrix`** cruza a classe real (`y_test`) com a prevista (`y_pred`).

Um exemplo de matriz com 90 imagens de teste:

```text
                  Previsto
                banana  laranja  maca
Real  banana      30       0      0
      laranja      0      27      3
      maca         0       2     28
```

- A **diagonal** (30, 27, 28) são os acertos.
- As demais células são as confusões: 3 laranjas foram classificadas como maçã e 2 maçãs como laranja. Faz sentido: ambas são redondas! Isso indica onde o dataset precisa de mais exemplos variados.

### Precision, recall e F1-score

O `classification_report` mostra três métricas por classe. Usando a classe **maçã** como exemplo:

| Métrica | Pergunta que responde | No exemplo |
|---------|----------------------|------------|
| **Precision** (precisão) | Quando o modelo disse "maçã", quantas vezes acertou? | 28 de 31 previsões → 90% |
| **Recall** (revocação) | De todas as maçãs reais, quantas o modelo encontrou? | 28 de 30 maçãs → 93% |
| **F1-score** | Um resumo que equilibra precision e recall | ≈ 92% |

Uma classe com recall baixo é "esquecida" pelo modelo; uma com precision baixa é "chutada" demais. O `support` indica quantas imagens daquela classe havia no teste.

## 🔍 Passo 8: Inferência no Python

Antes de ir para o celular, vamos usar o modelo como o app fará: com **uma foto nova**. Envie uma fotografia **inédita**, que não tenha sido usada no treinamento nem na avaliação, de preferência tirada por você.

```python
uploaded = files.upload()
arquivo = next(iter(uploaded))
imagem, _ = processar_imagem(arquivo, 0)
entrada = tf.expand_dims(imagem, axis=0).numpy().astype(np.float32)
predicao = model.predict(entrada, verbose=0)[0]
indice = np.argmax(predicao)
plt.imshow(imagem.numpy().astype('uint8'))
plt.axis('off')
plt.title(f'{class_names[indice]} — {predicao[indice]*100:.2f}%')
plt.show()
for classe, valor in zip(class_names, predicao):
    print(f'{classe}: {valor*100:.2f}%')
```

### Entendendo o código

- **`next(iter(uploaded))`** pega o nome do arquivo enviado.
- **`processar_imagem(arquivo, 0)`** reaproveita a mesma função do Passo 3. Usar **exatamente o mesmo pré-processamento** do treino é essencial. O `0` é um rótulo qualquer, ignorado (`_`).
- **`expand_dims(..., axis=0)`** transforma o formato `[224, 224, 3]` em `[1, 224, 224, 3]`: o modelo sempre espera um **batch**, mesmo que de uma imagem só.
- **`predict(...)[0]`** devolve as pontuações; o `[0]` pega as da primeira (e única) imagem do batch.
- **`argmax`** encontra a classe com a maior pontuação, e `class_names[indice]` traduz o número de volta para o nome.

Saída esperada (valores ilustrativos):

```text
banana: 97.42%
laranja: 1.13%
maca: 1.45%
```

> 💡 Guarde a variável `entrada` e o resultado `predicao`: no Passo 9 vamos usá-los para confirmar que o modelo exportado responde igual ao original.

## 📦 Passo 9: Exportando para TensorFlow Lite

### Por que exportar?

O modelo que treinamos vive dentro do Python, com toda a biblioteca TensorFlow (centenas de MB). O celular não roda Python. O **TensorFlow Lite** (hoje também chamado **LiteRT**) resolve isso:

- Converte o modelo em um **único arquivo `.tflite`**, compacto e otimizado.
- Oferece um **interpretador** leve, que roda esse arquivo em Android e iOS, sem Python e sem internet.

Vamos exportar o modelo em **Float32** (números decimais com precisão total), **sem quantização**. A *quantização* converte os pesos para números menores (como inteiros de 8 bits), reduzindo o arquivo em cerca de 4 vezes, mas exige cuidados extras no app; ficamos com a versão mais simples.

### Um modelo só para inferência

O modelo treinado contém a camada de **augmentation**, que só faz sentido no treino. Para o app, construímos uma versão "limpa", que reaproveita as mesmas camadas (com os mesmos pesos treinados), mas **pula** a augmentation e fixa o tamanho do batch em 1:

```python
entrada_export = tf.keras.Input(shape=(224, 224, 3), batch_size=1)
x = entrada_export
for camada in model.layers[1:]:
    if camada is data_augmentation:
        continue
    x = camada(x, training=False) if isinstance(camada, (tf.keras.Model, tf.keras.layers.Dropout)) else camada(x)
modelo_export = tf.keras.Model(entrada_export, x)
converter = tf.lite.TFLiteConverter.from_keras_model(modelo_export)
tflite_model = converter.convert()
Path('model.tflite').write_bytes(tflite_model)
Path('labels.txt').write_text('\n'.join(class_names), encoding='utf-8')
```

### Entendendo o código

- **`batch_size=1`** fixa a entrada em `[1, 224, 224, 3]`: o app sempre classificará uma foto por vez.
- **`model.layers[1:]`** percorre as camadas do modelo treinado, pulando a primeira (a camada `Input` original).
- **`continue`** pula a camada de augmentation.
- As demais camadas são reaplicadas em sequência. A MobileNetV2 (que é um `Model`) e o `Dropout` recebem `training=False`, para funcionarem em modo de uso.
- **`TFLiteConverter`** converte o modelo Keras para o formato TensorFlow Lite, e `write_bytes` salva o resultado em `model.tflite`.
- **`labels.txt`** recebe os nomes das classes, um por linha, **na mesma ordem** de `class_names`. O modelo só devolve números (posição 0, 1, 2); é esse arquivo que diz ao app que a posição 0 é "banana".

### Validando o modelo convertido

Toda conversão pode introduzir erros. Antes de levar o arquivo para o celular, rodamos o `.tflite` **no próprio Colab**, com o mesmo interpretador que o app usará, e comparamos com o resultado do Passo 8:

```python
interpreter = tf.lite.Interpreter(model_path='model.tflite')
interpreter.allocate_tensors()
inputs = interpreter.get_input_details()
outputs = interpreter.get_output_details()
print('Entrada:', inputs[0]['shape'], inputs[0]['dtype'])
print('Saída:', outputs[0]['shape'], outputs[0]['dtype'])
interpreter.set_tensor(inputs[0]['index'], entrada)
interpreter.invoke()
resultado = interpreter.get_tensor(outputs[0]['index'])[0]
print('Classe:', class_names[np.argmax(resultado)])
print('Pontuação:', np.max(resultado))
np.testing.assert_allclose(predicao, resultado, atol=1e-4, rtol=1e-3)
```

- **`allocate_tensors`** reserva a memória de entrada e saída.
- **`get_input_details` / `get_output_details`** informam o formato e o tipo que o modelo espera e devolve.
- **`set_tensor` → `invoke` → `get_tensor`** é o ciclo de inferência do TensorFlow Lite: colocar a imagem na entrada, executar o modelo e ler a saída. O app Flutter fará exatamente isso (Passo 12).
- **`assert_allclose`** confirma que as pontuações do `.tflite` são praticamente iguais às do modelo original. Se der erro, algo deu errado na exportação.

Dimensões esperadas: entrada `[1, 224, 224, 3]` float32; saída `[1, 3]` float32. Pequenas diferenças numéricas entre runtimes são normais.

### Download

```python
files.download('model.tflite')
files.download('labels.txt')
```

O navegador vai baixar os dois arquivos. O `model.tflite` deve ter cerca de 9 MB.

> ⚠️ A ordem de `labels.txt` deve ser preservada: `banana`, `laranja`, `maca` (uma classe por linha). Se a ordem mudar, o app vai exibir o nome errado para cada fruta, mesmo com o modelo acertando.

---

# Parte II — Desenvolvimento Flutter

A partir daqui, o trabalho de aprendizagem de máquina já está feito. O app Flutter tem três tarefas: **obter uma foto**, **transformá-la no mesmo formato usado no treino** e **mostrar o resultado**.

## 📱 Passo 10: Criando o Projeto Flutter

```bash
flutter doctor
flutter create smartvision
cd smartvision
flutter pub add flutter_litert image_picker image provider
```

| Pacote | Para que serve |
|--------|----------------|
| `flutter_litert` | Carrega o `model.tflite` e executa a inferência no aparelho |
| `image_picker` | Abre a câmera ou a galeria e devolve a foto escolhida |
| `image` | Decodifica, gira e redimensiona imagens em Dart puro |
| `provider` | Gerenciamento de estado ([Capítulo 4](./chapter_4.md)) |

O foco é **Android**. Confira os requisitos de SDK e de plataforma das versões instaladas dos pacotes. Este exemplo usa `dart:io` e não se destina ao Flutter Web.

### Estrutura e assets

```text
smartvision/
├── assets/
│   ├── model.tflite
│   └── labels.txt
├── lib/
│   ├── main.dart
│   ├── models/prediction.dart
│   ├── services/classifier_service.dart
│   ├── viewmodels/classifier_viewmodel.dart
│   └── views/home_view.dart
└── pubspec.yaml
```

Crie as pastas e copie os dois arquivos exportados no Passo 9 para `assets/`:

```bash
mkdir -p assets lib/models lib/services lib/viewmodels lib/views
```

**Assets** são arquivos empacotados junto com o app. Para que o Flutter os inclua, eles precisam ser declarados no `pubspec.yaml`. Ajuste a seção `flutter` existente (não duplique a chave):

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/model.tflite
    - assets/labels.txt
```

```bash
flutter pub get
```

> ⚠️ O YAML é sensível à indentação: use espaços, nunca tabulação, e mantenha os níveis como no exemplo.

### Arquitetura MVVM

Para não misturar interface, estado e inteligência artificial em um único arquivo, organizamos o app no padrão **MVVM** (*Model-View-ViewModel*):

```text
┌──────────┐  ações do usuário   ┌─────────────────────┐
│ HomeView │ ──────────────────► │ ClassifierViewModel │
│          │ ◄────────────────── │                     │
└──────────┘ notificação Provider└──────────┬──────────┘
                                            │
                                            ▼
                                 ┌─────────────────────┐     ┌──────────────┐
                                 │  ClassifierService  │ ──► │ Modelo TFLite│
                                 └──────────┬──────────┘     └──────────────┘
                                            │
                                            ▼
                                   List<Prediction> ──► ViewModel
```

| Camada | Responsabilidade | Analogia em um restaurante |
|--------|------------------|----------------------------|
| **View** | Apresenta a interface e repassa os toques | O salão e o cardápio |
| **ViewModel** | Gerencia o estado e as operações | O garçom: recebe o pedido, acompanha e avisa quando está pronto |
| **Service** | Encapsula pré-processamento e inferência | A cozinha: faz o trabalho pesado |
| **Model** | Representa os dados (a predição) | O prato servido |

O caminho de um clique, do início ao fim:

1. O usuário toca em **Tirar foto** na `HomeView`.
2. A View chama `selectImage` no `ClassifierViewModel`.
3. O ViewModel marca `isLoading = true` e avisa a tela, que mostra o indicador de carregamento.
4. O ViewModel abre a câmera e recebe a foto.
5. O ViewModel pede ao `ClassifierService` que classifique a foto.
6. O Service prepara a imagem, executa o modelo e devolve uma lista de `Prediction`.
7. O ViewModel guarda o resultado, marca `isLoading = false` e avisa a tela.
8. A View se reconstrói e mostra o resultado.

Com essa separação, você poderia trocar o modelo de frutas por um de animais mexendo só no Service e nos assets, sem tocar na tela.

## 🧩 Passo 11: Model

Começamos pela peça mais simples: uma classe que representa **uma** predição (uma classe e sua pontuação).

**Arquivo:** `lib/models/prediction.dart`

```dart
class Prediction {
  final String label;
  final double confidence;

  const Prediction({required this.label, required this.confidence});

  String get percentage => '${(confidence * 100).toStringAsFixed(2)}%';
}
```

- **`label`:** o nome da classe, lido do `labels.txt` (ex.: `banana`).
- **`confidence`:** a pontuação do softmax, entre 0 e 1 (ex.: `0.9742`).
- **`percentage`:** um *getter* que formata a pontuação para exibição (ex.: `97.42%`). Deixar essa formatação no Model evita repetir a conta na tela.

## ⚙️ Passo 12: Service

O Service é o coração do app: ele carrega o modelo e **repete, em Dart, o pré-processamento feito no Python**. Se a imagem chegar ao modelo em um formato diferente do usado no treino, as respostas ficam erradas, mesmo com um modelo excelente.

| Etapa | Python (Passo 3) | Flutter (este Service) |
|-------|------------------|------------------------|
| Ler o arquivo | `tf.io.read_file` | `file.readAsBytes()` |
| Decodificar para pixels RGB | `tf.io.decode_image(channels=3)` | `img.decodeImage` |
| Corrigir orientação | (fotos do dataset já estavam em pé) | `img.bakeOrientation` |
| Redimensionar para 224 × 224 | `tf.image.resize` (bilinear) | `img.copyResize` (linear) |
| Valores de 0 a 255, float32 | sim | `p.r.toDouble()`... |
| Formato `[1, 224, 224, 3]` | `tf.expand_dims` | lista aninhada `[[[[r, g, b]]]]` |
| Conversão para [-1, 1] | dentro do modelo | dentro do modelo (nada a fazer) |

**Arquivo:** `lib/services/classifier_service.dart`

```dart
import 'dart:io';
import 'package:flutter/services.dart';
import 'package:flutter_litert/native.dart';
import 'package:image/image.dart' as img;
import '../models/prediction.dart';

class ClassifierService {
  Interpreter? _interpreter;
  List<String> _labels = [];
  static const inputSize = 224;

  Future<void> loadModel() async {
    final text = await rootBundle.loadString('assets/labels.txt');
    _labels = text.split('\n').map((s) => s.trim())
        .where((s) => s.isNotEmpty).toList();
    _interpreter = await Interpreter.fromAsset('assets/model.tflite');
    final inputShape = _interpreter!.getInputTensor(0).shape;
    final outputShape = _interpreter!.getOutputTensor(0).shape;
    if (inputShape.join(',') != '1,224,224,3' ||
        outputShape.join(',') != '1,${_labels.length}') {
      dispose();
      throw StateError('Dimensões do modelo incompatíveis.');
    }
  }

  Future<List<Prediction>> classify(File file) async {
    final interpreter = _interpreter;
    if (interpreter == null) throw StateError('Modelo não carregado.');
    final decoded = img.decodeImage(await file.readAsBytes());
    if (decoded == null) throw FormatException('Imagem inválida.');
    final resized = img.copyResize(img.bakeOrientation(decoded),
        width: inputSize, height: inputSize,
        interpolation: img.Interpolation.linear);

    final input = [List.generate(inputSize, (y) =>
        List.generate(inputSize, (x) {
          final p = resized.getPixel(x, y);
          return [p.r.toDouble(), p.g.toDouble(), p.b.toDouble()];
        }))];
    final output = [List<double>.filled(_labels.length, 0.0)];
    interpreter.run(input, output);

    final predictions = List.generate(_labels.length, (i) =>
        Prediction(label: _labels[i], confidence: output[0][i]));
    predictions.sort((a, b) => b.confidence.compareTo(a.confidence));
    return predictions;
  }

  void dispose() {
    _interpreter?.close();
    _interpreter = null;
  }
}
```

### Entendendo o código

**`loadModel()`** (executado uma vez, ao abrir o app):

1. **`rootBundle.loadString`** lê o `labels.txt` dos assets. O `split('\n')` separa as linhas, o `trim()` remove espaços e quebras de linha do Windows (`\r`), e o `where` descarta linhas vazias. Resultado: `['banana', 'laranja', 'maca']`.
2. **`Interpreter.fromAsset`** carrega o `model.tflite` na memória. O `Interpreter` é o mesmo conceito do `tf.lite.Interpreter` usado no Passo 9.
3. A verificação das **dimensões** (`shape`) é uma proteção: se alguém trocar o modelo por um com outro tamanho de entrada ou outra quantidade de classes, o app avisa com uma mensagem clara em vez de produzir resultados sem sentido.

**`classify(file)`** (executado a cada foto):

1. **`decodeImage`** transforma os bytes do arquivo (JPG/PNG) em uma imagem com pixels acessíveis. Se o arquivo não for uma imagem válida, devolve `null`.
2. **`bakeOrientation`** corrige a rotação. Câmeras de celular costumam salvar a foto "deitada" e apenas anotar nos metadados (EXIF) que ela deve ser girada. Sem essa correção, o modelo veria a fruta de lado.
3. **`copyResize`** redimensiona para 224 × 224, como no Python.
4. **`input`** monta o tensor de entrada como **listas aninhadas** no formato `[1][224][224][3]`: uma lista com 1 imagem → 224 linhas (`y`) → 224 pixels (`x`) → 3 valores (`r`, `g`, `b`). Os valores vão de 0 a 255, como `double`.
5. **`output`** é uma lista "vazia" no formato `[1][3]` que o interpretador vai preencher com as pontuações.
6. **`interpreter.run(input, output)`** executa o modelo: o equivalente ao `set_tensor` → `invoke` → `get_tensor` do Passo 9.
7. Cada pontuação vira uma `Prediction`, associando a posição `i` ao nome `_labels[i]`. Por fim, a lista é **ordenada da maior para a menor pontuação**, então o primeiro item é a resposta do modelo.

**`dispose()`** libera a memória nativa ocupada pelo modelo. Diferente de objetos Dart comuns, o interpretador não é limpo automaticamente pelo coletor de lixo.

> ⚠️ **Não divida os pixels por 255.** É comum ver isso em outros tutoriais, mas o nosso modelo já contém a camada `Rescaling`, que espera valores de 0 a 255. Dividir aqui faria a imagem chegar "quase preta" ao modelo. Este serviço pressupõe o modelo Float32 exportado neste capítulo.

> 💡 A inferência síncrona pode travar a interface por um instante. Em produção, avalie executá-la em um **isolate** ([Capítulo 10](./chapter_10.md#-performance)).

## 🧠 Passo 13: ViewModel

O ViewModel é o intermediário entre a tela e o Service. Ele guarda o **estado** do app e expõe **ações** que a tela pode chamar. Como estende `ChangeNotifier`, toda vez que chama `notifyListeners()`, a tela que o observa é redesenhada ([Capítulo 4](./chapter_4.md)).

**Arquivo:** `lib/viewmodels/classifier_viewmodel.dart`

```dart
import 'dart:io';
import 'package:flutter/foundation.dart';
import 'package:image_picker/image_picker.dart';
import '../models/prediction.dart';
import '../services/classifier_service.dart';

class ClassifierViewModel extends ChangeNotifier {
  final _service = ClassifierService();
  final _picker = ImagePicker();
  File? selectedImage;
  List<Prediction> predictions = [];
  bool isLoading = false;
  bool isReady = false;
  String? error;
  bool _disposed = false;

  Prediction? get bestPrediction => predictions.isEmpty ? null : predictions.first;

  void _update() {
    if (!_disposed) notifyListeners();
  }

  Future<void> initialize() async {
    if (isLoading || isReady) return;
    isLoading = true;
    error = null;
    _update();
    try {
      await _service.loadModel();
      if (!_disposed) isReady = true;
    } catch (e) {
      error = 'Erro ao carregar modelo: $e';
    } finally {
      isLoading = false;
      if (_disposed) _service.dispose();
      _update();
    }
  }

  Future<void> selectImage(ImageSource source) async {
    if (!isReady || isLoading) return;
    isLoading = true;
    error = null;
    _update();
    try {
      final image = await _picker.pickImage(source: source,
          imageQuality: 90, maxWidth: 1600, maxHeight: 1600);
      if (image == null || _disposed) return;
      selectedImage = File(image.path);
      predictions = [];
      _update();
      predictions = await _service.classify(selectedImage!);
    } catch (e) {
      error = 'Erro na classificação: $e';
    } finally {
      isLoading = false;
      if (_disposed) _service.dispose();
      _update();
    }
  }

  void clear() {
    if (isLoading) return;
    selectedImage = null;
    predictions = [];
    error = null;
    _update();
  }

  @override
  void dispose() {
    _disposed = true;
    if (!isLoading) _service.dispose();
    super.dispose();
  }
}
```

### Entendendo o código

**O estado do app:**

| Campo | Significado |
|-------|-------------|
| `selectedImage` | A foto escolhida (ou `null`, se nenhuma) |
| `predictions` | As pontuações das classes, da maior para a menor |
| `isLoading` | `true` enquanto o modelo carrega ou uma foto é classificada |
| `isReady` | `true` quando o modelo foi carregado com sucesso |
| `error` | Mensagem de erro para exibir (ou `null`) |
| `bestPrediction` | Atalho para a primeira predição, a vencedora |

**As ações:**

- **`initialize()`** carrega o modelo. A primeira linha (`if (isLoading || isReady) return;`) impede carregar duas vezes. O bloco `try/catch/finally` garante que, dando certo ou errado, `isLoading` volta a `false` e a tela é atualizada.
- **`selectImage(source)`** abre a câmera ou a galeria (`ImageSource.camera` ou `ImageSource.gallery`), mostra a foto escolhida e pede a classificação. Os parâmetros `maxWidth`, `maxHeight` e `imageQuality` reduzem fotos enormes logo na origem, deixando o processamento mais rápido. Se o usuário cancelar, `pickImage` devolve `null` e nada acontece.
- **`clear()`** limpa a foto e o resultado.

**Detalhes de robustez:**

- Repare que `_update()` é chamado **duas vezes** em `selectImage`: uma para mostrar a foto assim que ela é escolhida, e outra no final, para mostrar o resultado.
- **`_disposed`** e **`_update()`** evitam um erro clássico: chamar `notifyListeners()` depois que o ViewModel foi descartado (por exemplo, se o app fechar enquanto a foto ainda está sendo processada).
- **`dispose()`** libera o modelo da memória quando o ViewModel deixa de existir. Se uma operação ainda estiver em andamento, a liberação acontece no `finally` dela.

## 🎨 Passo 14: View

A View apenas **desenha o estado** do ViewModel e **repassa os toques** para ele. Ela não sabe nada sobre TensorFlow Lite.

**Arquivo:** `lib/views/home_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';
import 'package:provider/provider.dart';
import '../viewmodels/classifier_viewmodel.dart';

class HomeView extends StatelessWidget {
  const HomeView({super.key});

  @override
  Widget build(BuildContext context) {
    final vm = context.watch<ClassifierViewModel>();
    final best = vm.bestPrediction;
    final enabled = vm.isReady && !vm.isLoading;

    return Scaffold(
      appBar: AppBar(
        title: const Text('SmartVision'),
        centerTitle: true,
        actions: [IconButton(
          onPressed: vm.isLoading ? null : vm.clear,
          icon: const Icon(Icons.refresh),
        )],
      ),
      body: ListView(
        padding: const EdgeInsets.all(20),
        children: [
          const Text('Classificador inteligente',
              style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold)),
          const SizedBox(height: 8),
          const Text('Selecione uma imagem para identificar a fruta.'),
          const SizedBox(height: 20),
          Container(
            height: 280,
            decoration: BoxDecoration(color: Colors.grey.shade200,
                borderRadius: BorderRadius.circular(20)),
            clipBehavior: Clip.antiAlias,
            child: vm.selectedImage != null
                ? Image.file(vm.selectedImage!, fit: BoxFit.contain)
                : const Column(mainAxisAlignment: MainAxisAlignment.center,
                    children: [Icon(Icons.image_search, size: 70),
                      Text('Nenhuma imagem selecionada')]),
          ),
          const SizedBox(height: 20),
          FilledButton.icon(
            onPressed: enabled ? () => vm.selectImage(ImageSource.camera) : null,
            icon: const Icon(Icons.camera_alt), label: const Text('Tirar foto')),
          OutlinedButton.icon(
            onPressed: enabled ? () => vm.selectImage(ImageSource.gallery) : null,
            icon: const Icon(Icons.photo_library), label: const Text('Abrir galeria')),
          const SizedBox(height: 20),
          if (vm.isLoading) const Center(child: CircularProgressIndicator()),
          if (vm.error != null) Text(vm.error!, style: const TextStyle(color: Colors.red)),
          if (!vm.isReady && !vm.isLoading)
            OutlinedButton(onPressed: vm.initialize, child: const Text('Recarregar modelo')),
          if (best != null && !vm.isLoading)
            Card(child: Padding(padding: const EdgeInsets.all(20),
              child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
                const Text('Resultado'),
                const SizedBox(height: 8),
                Text(best.confidence >= 0.70 ? best.label.toUpperCase() : 'Resultado inconclusivo',
                    style: const TextStyle(fontSize: 28, fontWeight: FontWeight.bold)),
                Text('Pontuação: ${best.percentage}'),
                const SizedBox(height: 20),
                for (final p in vm.predictions) ...[
                  Row(mainAxisAlignment: MainAxisAlignment.spaceBetween,
                      children: [Text(p.label), Text(p.percentage)]),
                  const SizedBox(height: 6),
                  LinearProgressIndicator(value: p.confidence.clamp(0.0, 1.0).toDouble(), minHeight: 8),
                  const SizedBox(height: 15),
                ],
              ]),
            )),
          const SizedBox(height: 20),
          const Center(child: Text('Machine Learning • Offline')),
        ],
      ),
    );
  }
}
```

### Entendendo o código

- **`context.watch<ClassifierViewModel>()`** obtém o ViewModel e "assina" suas mudanças: a cada `notifyListeners()`, o `build` roda de novo com os valores atualizados.
- **`enabled`** concentra a regra "os botões só funcionam com o modelo pronto e nada em andamento". Passar `null` para `onPressed` desabilita o botão (ele fica acinzentado).
- A área da imagem mostra a foto escolhida (`Image.file`) ou um ícone com a mensagem "Nenhuma imagem selecionada".
- Os **`if` dentro da lista de `children`** exibem cada elemento só quando faz sentido: o indicador de carregamento, a mensagem de erro, o botão "Recarregar modelo" (se o carregamento falhou) e o cartão de resultado.
- O cartão mostra a classe vencedora em destaque e, com o `for`, uma linha e uma barra de progresso (`LinearProgressIndicator`) para **cada** classe. A barra vai de 0 a 1, o mesmo intervalo da pontuação. O `...` (operador *spread*) insere os vários widgets de cada volta do `for` diretamente na lista.

### O limiar de 70%

Se a maior pontuação for menor que 0,70, o app mostra **"Resultado inconclusivo"** em vez do nome da fruta. Isso evita exibir com destaque uma resposta em que o próprio modelo está dividido (por exemplo, 45% laranja e 40% maçã).

> ⚠️ O limiar de 70% é apenas uma decisão didática. Lembre-se do softmax (Passo 5): o modelo **só conhece três respostas** e é obrigado a distribuir 100% entre elas. Ao ver uma pera, um tomate ou um gato, ele pode responder "maçã: 95%" com toda a convicção. O limiar **não** é um detector confiável de objetos fora do dataset. Para isso, seria preciso, por exemplo, treinar uma classe extra "outros" com imagens variadas.

## 🏁 Passo 15: Main

O `main.dart` liga tudo: cria o ViewModel, disponibiliza-o para a árvore de widgets e abre a tela inicial.

**Arquivo:** `lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'viewmodels/classifier_viewmodel.dart';
import 'views/home_view.dart';

void main() => runApp(const SmartVisionApp());

class SmartVisionApp extends StatelessWidget {
  const SmartVisionApp({super.key});

  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => ClassifierViewModel()..initialize(),
      child: MaterialApp(
        title: 'SmartVision',
        debugShowCheckedModeBanner: false,
        theme: ThemeData(useMaterial3: true, colorSchemeSeed: Colors.green),
        home: const HomeView(),
      ),
    );
  }
}
```

- **`ChangeNotifierProvider`** cria o ViewModel uma única vez e o torna acessível a qualquer widget abaixo dele (como a `HomeView`, com `context.watch`). Ele também chama o `dispose()` do ViewModel automaticamente quando o app é encerrado.
- **`..initialize()`** é o **operador cascata** do Dart: cria o ViewModel, chama `initialize()` nele e devolve o próprio ViewModel (e não o resultado de `initialize`). Assim, o modelo começa a carregar assim que o app abre.
- **`colorSchemeSeed: Colors.green`** gera automaticamente uma paleta de cores Material 3 a partir do verde.

## ▶️ Passo 16: Execução e Testes

Conecte um aparelho Android com depuração USB habilitada ou inicie um emulador:

```bash
flutter devices
flutter analyze
flutter run
```

- **`flutter devices`** lista os aparelhos disponíveis.
- **`flutter analyze`** procura erros e avisos no código antes de executar.
- **`flutter run`** compila e instala o app. A primeira compilação demora alguns minutos, porque os plugins nativos do TensorFlow Lite são baixados e compilados.

Notas por plataforma:

- **iOS:** inclua `NSCameraUsageDescription` e `NSPhotoLibraryUsageDescription` no `ios/Runner/Info.plist` (as mensagens que o sistema mostra ao pedir permissão) e confira os requisitos nativos dos plugins.
- **Android:** o `image_picker` usa os mecanismos de seleção/captura do sistema; consulte a documentação da versão instalada.
- **Produção:** no Android, o sistema pode encerrar o app enquanto a câmera está aberta, e a foto se perde. Implemente a recuperação dessa seleção com `retrieveLostData()`.

> 💡 No emulador, a "câmera" costuma exibir uma cena virtual. Para testar de verdade, use um aparelho físico ou arraste fotos para a galeria do emulador.

### Experimentos

Testar um modelo de ML é diferente de testar um app comum: não basta ver se "funciona", é preciso descobrir **em que condições ele acerta e erra**. Faça os testes abaixo e preencha a tabela:

| Teste | Condição | O que observar | Resultado observado |
|-------|----------|----------------|---------------------|
| 1 | Maçã com boa iluminação | Caso fácil: deve acertar com pontuação alta | Preencher |
| 2 | Banana com pouca iluminação | Quanto a pontuação cai? | Preencher |
| 3 | Laranja com fundo colorido | O fundo confunde o modelo? | Preencher |
| 4 | Maçã parcialmente oculta | Uma parte da fruta é suficiente? | Preencher |
| 5 | Banana em diferentes ângulos | O data augmentation ajudou? | Preencher |
| 6 | Pera (classe desconhecida) | O modelo "inventa" uma resposta? | Preencher |
| 7 | Duas frutas na mesma fotografia | O que acontece quando há mais de uma resposta certa? | Preencher |
| 8 | Classificação em modo avião | Funciona mesmo sem internet? | Preencher |

Para cada teste, registre a classe real, a classe prevista e a pontuação. Compare também o resultado do Python (Passo 8) e do Flutter com a **mesma imagem**: as pontuações devem ser parecidas. Pequenas variações são normais, porque os algoritmos de redimensionamento do TensorFlow e do pacote `image` não são idênticos.

> 💡 Os testes 6 e 7 mostram limitações importantes: um **classificador** sempre escolhe uma das classes que conhece e assume que há **um** objeto por foto. Localizar vários objetos em uma imagem é outra tarefa, chamada **detecção de objetos**.

### Solução de problemas

| Problema | Verificação |
|----------|-------------|
| Asset não encontrado | Caminho e indentação no `pubspec.yaml`; pare o app e rode `flutter run` de novo (o Hot Reload não recarrega assets novos) |
| Modelo incompatível | Formato Float32 e dimensões de entrada/saída |
| Rótulos incorretos | A ordem de `labels.txt` deve ser igual à do treinamento |
| Pontuações estranhas | Verifique RGB, redimensionamento e normalização (não divida por 255) |
| Sempre a mesma classe | Compare com o Python usando a mesma foto; se o Python também erra, o problema está no dataset ou no treino |
| Erro de compilação nativa | Execute `flutter doctor` e confira os requisitos dos plugins |
| Acurácia baixa no smartphone | Colete imagens semelhantes ao ambiente real e treine de novo |
| Câmera indisponível | Teste em aparelho físico e verifique as permissões |

Para gerar um APK depois de validar o app (veja o [Capítulo 9](./chapter_9.md)):

```bash
flutter build apk --release
```

O APK normalmente fica em `build/app/outputs/flutter-apk/app-release.apk`.

---

# Parte III — Atividade

## 🎯 Atividade Prática

Em equipes, desenvolvam um aplicativo Flutter com um **modelo próprio** de classificação de imagens. Sugestões:

| Projeto | Classes possíveis |
|---------|-------------------|
| EcoScan | Papel, plástico, vidro, metal |
| AgroVision | Folha saudável e categorias de sintomas visuais |
| GestureAI | Pedra, papel, tesoura |
| AnimalVision | Cachorro, gato, cavalo |
| FruitCheck | Verde, madura, deteriorada |
| VehicleAI | Carro, motocicleta, ônibus, caminhão |

> 💡 **Para adaptar o SmartVision ao seu projeto**, só três coisas mudam: as pastas do dataset, a lista `class_names` no notebook e os arquivos em `assets/`. O código Flutter funciona com qualquer número de classes, porque lê os nomes do `labels.txt`.

### Checklist de entrega

- [ ] Dataset com pelo menos três classes.
- [ ] Notebook Python com treinamento, validação e teste.
- [ ] Curvas de *accuracy* e *loss* e matriz de confusão.
- [ ] Modelo TFLite e arquivo de rótulos.
- [ ] Aplicação Flutter com MVVM e Provider.
- [ ] Câmera e galeria funcionais.
- [ ] Demonstração de inferência offline.
- [ ] README com instruções de instalação e execução.
- [ ] Repositório GitHub com código e notebook.
- [ ] Vídeo demonstrativo no YouTube.

### Critérios de avaliação (sugestão)

| Critério | Pontos |
|----------|-------:|
| Dataset | 1,5 |
| Treinamento | 2,0 |
| Avaliação do modelo | 1,5 |
| Integração Flutter | 2,0 |
| Interface | 1,0 |
| Arquitetura e organização | 1,0 |
| Documentação e vídeo | 1,0 |
| **Total** | **10,0** |

### Organização do repositório

```text
flutter-machine-learning/
├── README.md
├── notebook/SmartVision_Training.ipynb
├── dataset/README.md
├── trained_model/
│   ├── model.tflite
│   └── labels.txt
├── smartvision/
└── atividade/desafio.md
```

> ⚠️ Documente a origem e a licença das imagens. Evite publicar dados pessoais ou fotografias sem autorização. Não inclua arquivos grandes desnecessários no Git; se preciso, disponibilize o dataset separadamente, com instruções de obtenção.

### Questões para discussão

1. Qual a diferença entre treinamento e inferência?
2. Por que utilizar *transfer learning*?
3. Qual a finalidade do *data augmentation*?
4. Por que o pré-processamento deve ser consistente no Python e no Flutter?
5. O que acontece se alterarmos a ordem dos rótulos?
6. Por que uma classe desconhecida pode receber pontuação alta?
7. Quais as vantagens e limitações da inferência local?
8. Qual a diferença entre classificação e detecção de objetos?
9. Como a quantização pode reduzir o tamanho do modelo?
10. Como melhorar a generalização em ambientes reais?

> 📝 **Nota técnica:** os códigos deste capítulo não foram executados integralmente no Colab nem compilados em um aparelho Android durante a elaboração do texto. Valide o ambiente e as versões dos plugins antes de usar em aula. Os resultados dependem do dataset e do treinamento efetivamente realizados; o modelo e o dataset são produzidos durante a atividade.

## 📝 Resumo do Capítulo

- **Aprendizagem de máquina** é ensinar por exemplos: em vez de escrever regras, mostramos imagens rotuladas e o modelo ajusta seus **pesos** para acertar.
- Dividimos os dados em **treino** (estudar), **validação** (simulado) e **teste** (prova final) para medir se o modelo **generaliza** ou só **decorou** (overfitting).
- Com **transfer learning**, reaproveitamos a MobileNetV2, que já sabe enxergar, e treinamos apenas um classificador pequeno no final.
- **Data augmentation**, **dropout** e **early stopping** ajudam a combater o overfitting.
- Avaliamos com **curvas de aprendizado**, **acurácia de teste** e **matriz de confusão**.
- Exportamos para **TensorFlow Lite** e validamos que o `.tflite` responde igual ao modelo original.
- No Flutter, o **Service** repete o pré-processamento do Python, o **ViewModel** guarda o estado e a **View** apenas desenha.
- Um classificador **sempre** escolhe uma das classes que conhece: a pontuação não é garantia de acerto.

## 📖 Recursos Adicionais

- [Google Colab](https://colab.research.google.com/)
- [Machine Learning Crash Course (Google, em português)](https://developers.google.com/machine-learning/crash-course?hl=pt-br)
- [TensorFlow: Transfer Learning](https://www.tensorflow.org/tutorials/images/transfer_learning)
- [TensorFlow: Data augmentation](https://www.tensorflow.org/tutorials/images/data_augmentation)
- [Fruits-360](https://github.com/fruits-360/fruits-360-100x100)
- [flutter_litert](https://pub.dev/packages/flutter_litert)
- [image_picker](https://pub.dev/packages/image_picker)
- [image](https://pub.dev/packages/image)
- [provider](https://pub.dev/packages/provider)
- [Documentação do Flutter](https://docs.flutter.dev/)
