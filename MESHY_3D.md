# Как заменить локального зайчика на настоящий GLB

1. В Meshy 3D выберите **Image to 3D** и загрузите фото зайчика.
2. Для сайта задайте `Smart Topology`, `Quad`, примерно `8 000` полигонов и включите текстуры/PBR.
3. Скачайте результат в формате `.glb` и положите его в `assets/bunny.glb`.
4. В `index.html` подключите `GLTFLoader`:

```js
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";
```

5. В `initModel()` замените процедурную группу `bunny` на загрузку:

```js
const loader = new GLTFLoader();
loader.load("assets/bunny.glb", (file) => {
  file.scene.scale.setScalar(3.2);
  file.scene.position.y = .05;
  world.add(file.scene);
});
```

В текущей версии сайта уже подключён настоящий файл `assets/bunny.glb`, распакованный из присланного ZIP. Он вращается мышью, приближается колесом и слегка покачивается в модальном окне подарка.
