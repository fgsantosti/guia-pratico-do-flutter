# Capítulo 11 - Aprendizagem de Máquina com Flutter

## 📋 Índice

1. [Introdução](#-introdução)
2. [Fundamentos e Arquitetura](#-fundamentos-e-arquitetura)
3. [Passo 1: Configurando o Google Colab](#-passo-1-configurando-o-google-colab)
4. [Passo 2: Preparando o Dataset](#-passo-2-preparando-o-dataset)
5. [Passo 3: Pré-processamento](#-passo-3-pré-processamento)
6. [Passo 4: Data Augmentation](#-passo-4-data-augmentation)
7. [Passo 5: Construindo o Modelo](#-passo-5-construindo-o-modelo)
8. [Passo 6: Treinamento](#-passo-6-treinamento)
9. [Passo 7: Avaliação](#-passo-7-avaliação)
10. [Passo 8: Inferência no Python](#-passo-8-inferência-no-python)
11. [Passo 9: Exportando para TensorFlow Lite](#-passo-9-exportando-para-tensorflow-lite)
12. [Passo 10: Criando o Projeto Flutter](#-passo-10-criando-o-projeto-flutter)
13. [Passo 11: Model](#-passo-11-model)
14. [Passo 12: Service](#-passo-12-service)
15. [Passo 13: ViewModel](#-passo-13-viewmodel)
16. [Passo 14: View](#-passo-14-view)
17. [Passo 15: Main](#-passo-15-main)
18. [Passo 16: Execução e Testes](#-passo-16-execução-e-testes)
19. [Atividade Prática](#-atividade-prática)
20. [Recursos Adicionais](#-recursos-adicionais)

## 🚀 Introdução

Neste capítulo vamos desenvolver o **SmartVision**, um aplicativo capaz de classificar imagens de **maçãs, bananas e laranjas** usando um modelo de aprendizagem de máquina executado **diretamente no aparelho**, sem depender de uma API externa.

O usuário tira uma foto ou escolhe uma imagem da galeria e vê a categoria prevista, com a pontuação de cada uma das três classes.

O capítulo tem duas partes:

- **Parte I (Python):** treinamos e avaliamos o modelo no Google Colab e o exportamos para o formato `.tflite`.
- **Parte II (Flutter):** integramos câmera, galeria e inferência local em um app organizado com **MVVM** e **Provider** ([Capítulo 4](./chapter_4.md)).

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

- Noções básicas de Python, Dart, Flutter e Provider.
- Uma conta Google para usar o Colab.
- Flutter SDK configurado ([Apêndice A](./appendix_a.md)).
- Um smartphone Android ou emulador com suporte a câmera/galeria.

> 💡 O **treinamento** precisa de internet; a **inferência** no aplicativo, não.

| Tecnologia | Finalidade |
|------------|------------|
| Google Colab | Ambiente de treinamento |
| TensorFlow / Keras | Construção e avaliação do modelo |
| MobileNetV2 | Extração de características visuais |
| TensorFlow Lite / LiteRT | Inferência no dispositivo |
| Flutter / Dart | Desenvolvimento mobile |
| Provider | Gerenciamento de estado |

## 🧠 Fundamentos e Arquitetura

| Conceito | Definição |
|----------|-----------|
| Dataset | Conjunto de exemplos usados no aprendizado |
| Classe | Categoria associada a cada imagem |
| Treinamento | Ajuste dos parâmetros do modelo |
| Validação | Acompanhamento do desempenho durante o treinamento |
| Teste | Avaliação final com dados não usados no ajuste |
| Inferência | Predição a partir de dados novos |
| Transfer learning | Reutilização do conhecimento de uma rede pré-treinada |
| Overfitting | Bom desempenho no treino, mas baixa generalização |
| Época | Uma passagem completa pelo conjunto de treinamento |
| Batch | Grupo de exemplos processados em uma etapa |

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

---

# Parte I — Treinamento com Python

## 🐍 Passo 1: Configurando o Google Colab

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

## 🍎 Passo 2: Preparando o Dataset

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

Compacte a pasta `dataset` em `dataset.zip`, **preservando a pasta raiz** dentro do ZIP.

> ⚠️ Use frutas diferentes, com fundos e iluminações variados. Imagens quase idênticas, ou da mesma sequência de captura, **não** devem aparecer em conjuntos distintos (treino e teste, por exemplo): isso infla a acurácia. O exemplo abaixo pressupõe imagens independentes; se houver sequências, separe por exemplar físico ou sessão antes de dividir os dados.

### Upload e extração

```python
from google.colab import files
import zipfile

files.upload()  # selecione dataset.zip

with zipfile.ZipFile('dataset.zip') as z:
    z.extractall('/content')

dataset_dir = Path('/content/dataset')
assert dataset_dir.is_dir(), 'Verifique a estrutura do ZIP.'
```

### Leitura dos arquivos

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

### Separação estratificada

Para 600 imagens, a divisão de exemplo é 420 para treinamento (70%), 90 para validação (15%) e 90 para teste (15%). A **estratificação** preserva aproximadamente a proporção das classes em cada conjunto.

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

## 🖼 Passo 3: Pré-processamento

O modelo recebe imagens RGB de **224 × 224 × 3**: cada pixel tem três canais de cor. O tensor de uma única imagem tem formato `[1, 224, 224, 3]`, com valores `float32` entre 0 e 255. A normalização será feita **dentro do próprio modelo**.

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

### Visualizando as imagens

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

## 🔄 Passo 4: Data Augmentation

O *data augmentation* cria variações das imagens durante o treinamento para melhorar a generalização. As transformações ficam **desativadas** na validação, no teste e na inferência.

```python
data_augmentation = tf.keras.Sequential([
    tf.keras.layers.RandomFlip('horizontal'),
    tf.keras.layers.RandomRotation(0.15),
    tf.keras.layers.RandomZoom(0.15),
    tf.keras.layers.RandomContrast(0.15),
], name='augmentation')
```

## 🏗 Passo 5: Construindo o Modelo

A **MobileNetV2** é uma arquitetura leve, pré-treinada no ImageNet. Vamos congelar seus pesos e treinar apenas a nova camada classificadora.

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

| Camada | Função |
|--------|--------|
| Input | Recebe a imagem RGB |
| Augmentation | Aplica transformações no treino |
| Rescaling | Converte os valores para [-1, 1] |
| MobileNetV2 | Extrai características |
| GlobalAveragePooling2D | Resume os mapas de características |
| Dropout | Regularização |
| Dense + Softmax | Produz uma pontuação por classe |

A função **softmax** transforma os *logits* em valores cuja soma é 1. A classe com maior pontuação é a predição.

> ⚠️ Uma pontuação alta **não é garantia** de que a classificação esteja correta.

## 🏋️ Passo 6: Treinamento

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

- **Adam** ajusta os pesos.
- A função **loss** mede o erro.
- **EarlyStopping** interrompe o treino quando a validação para de melhorar e restaura os melhores pesos observados.

> 💡 O número de épocas é um **limite**, não uma garantia de que todas serão executadas.

## 📊 Passo 7: Avaliação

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

> 💡 Se a acurácia de treino aumenta enquanto a de validação piora, pode haver **overfitting**.

### Teste final

```python
loss, accuracy = model.evaluate(test_dataset)
print(f'Loss: {loss:.4f}')
print(f'Acurácia de teste: {accuracy * 100:.2f}%')
```

### Matriz de confusão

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

A **diagonal** indica os acertos; as demais células mostram as confusões entre categorias. Compare também *precision*, *recall* e *F1-score* por classe.

## 🔍 Passo 8: Inferência no Python

Envie uma fotografia **inédita**, que não tenha sido usada no treinamento nem na avaliação.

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

## 📦 Passo 9: Exportando para TensorFlow Lite

Vamos exportar o modelo em **Float32, sem quantização**, para simplificar a integração. Construímos um grafo específico de inferência que reutiliza as camadas treinadas, **sem** as operações aleatórias de augmentation.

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

### Validando o modelo convertido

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

Dimensões esperadas: entrada `[1, 224, 224, 3]` float32; saída `[1, 3]` float32. Pequenas diferenças numéricas entre runtimes são normais.

### Download

```python
files.download('model.tflite')
files.download('labels.txt')
```

> ⚠️ A ordem de `labels.txt` deve ser preservada: `banana`, `laranja`, `maca` (uma classe por linha). Ela precisa ser a mesma usada no treinamento.

---

# Parte II — Desenvolvimento Flutter

## 📱 Passo 10: Criando o Projeto Flutter

```bash
flutter doctor
flutter create smartvision
cd smartvision
flutter pub add flutter_litert image_picker image provider
```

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

Crie as pastas e copie os dois arquivos exportados para `assets/`:

```bash
mkdir -p assets lib/models lib/services lib/viewmodels lib/views
```

No `pubspec.yaml`, ajuste a seção `flutter` existente (não duplique a chave):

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

### Arquitetura MVVM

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

| Camada | Responsabilidade |
|--------|------------------|
| **View** | Apresenta a interface |
| **ViewModel** | Gerencia o estado e as operações |
| **Service** | Encapsula pré-processamento e inferência |
| **Model** | Representa a predição |

## 🧩 Passo 11: Model

**Arquivo:** `lib/models/prediction.dart`

```dart
class Prediction {
  final String label;
  final double confidence;

  const Prediction({required this.label, required this.confidence});

  String get percentage => '${(confidence * 100).toStringAsFixed(2)}%';
}
```

## ⚙️ Passo 12: Service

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

> ⚠️ **Não divida os pixels por 255.** O modelo já contém a camada `Rescaling`. Este serviço pressupõe o modelo Float32 exportado neste capítulo.

> 💡 A inferência síncrona pode travar a interface por um instante. Em produção, avalie executá-la em um **isolate** ([Capítulo 10](./chapter_10.md#-performance)).

## 🧠 Passo 13: ViewModel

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

## 🎨 Passo 14: View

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

> ⚠️ O limiar de 70% é apenas uma decisão didática. O modelo pode atribuir pontuação alta a uma fruta que ele não conhece; esse limiar **não** é um detector confiável de objetos fora do dataset.

## 🏁 Passo 15: Main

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

## ▶️ Passo 16: Execução e Testes

Conecte um aparelho Android com depuração USB habilitada ou inicie um emulador:

```bash
flutter devices
flutter analyze
flutter run
```

- **iOS:** inclua `NSCameraUsageDescription` e `NSPhotoLibraryUsageDescription` no `ios/Runner/Info.plist` e confira os requisitos nativos dos plugins.
- **Android:** o `image_picker` usa os mecanismos de seleção/captura do sistema; consulte a documentação da versão instalada.
- **Produção:** implemente também a recuperação de seleção perdida com `retrieveLostData()`.

### Experimentos

| Teste | Condição | Resultado observado |
|-------|----------|---------------------|
| 1 | Maçã com boa iluminação | Preencher |
| 2 | Banana com pouca iluminação | Preencher |
| 3 | Laranja com fundo colorido | Preencher |
| 4 | Maçã parcialmente oculta | Preencher |
| 5 | Banana em diferentes ângulos | Preencher |
| 6 | Pera (classe desconhecida) | Preencher |
| 7 | Duas frutas na mesma fotografia | Preencher |
| 8 | Classificação em modo avião | Preencher |

Registre a classe real, a classe prevista e a pontuação. Compare o resultado do Python e do Flutter com a **mesma imagem**: diferenças de redimensionamento e orientação podem causar pequenas variações.

### Solução de problemas

| Problema | Verificação |
|----------|-------------|
| Asset não encontrado | Caminho e indentação no `pubspec.yaml`; reinicie o app |
| Modelo incompatível | Formato Float32 e dimensões de entrada/saída |
| Rótulos incorretos | A ordem de `labels.txt` deve ser igual à do treinamento |
| Pontuações estranhas | Verifique RGB, redimensionamento e normalização |
| Erro de compilação nativa | Execute `flutter doctor` e confira os requisitos dos plugins |
| Acurácia baixa no smartphone | Colete imagens semelhantes ao ambiente real |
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
2. Por que usar *transfer learning*?
3. Qual a finalidade do *data augmentation*?
4. Por que o pré-processamento deve ser consistente no Python e no Flutter?
5. O que acontece se alterarmos a ordem dos rótulos?
6. Por que uma classe desconhecida pode receber pontuação alta?
7. Quais as vantagens e limitações da inferência local?
8. Qual a diferença entre classificação e detecção de objetos?
9. Como a quantização pode reduzir o tamanho do modelo?
10. Como melhorar a generalização em ambientes reais?

> 📝 **Nota técnica:** os códigos deste capítulo não foram executados integralmente no Colab nem compilados em um aparelho Android durante a elaboração do texto. Valide o ambiente e as versões dos plugins antes de usar em aula. Os resultados dependem do dataset e do treinamento efetivamente realizados; o modelo e o dataset são produzidos durante a atividade.

## 📖 Recursos Adicionais

- [Google Colab](https://colab.research.google.com/)
- [TensorFlow: Transfer Learning](https://www.tensorflow.org/tutorials/images/transfer_learning)
- [Fruits-360](https://github.com/fruits-360/fruits-360-100x100)
- [flutter_litert](https://pub.dev/packages/flutter_litert)
- [image_picker](https://pub.dev/packages/image_picker)
- [image](https://pub.dev/packages/image)
- [provider](https://pub.dev/packages/provider)
- [Documentação do Flutter](https://docs.flutter.dev/)
