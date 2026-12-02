# AI Noise Reduction

## ⚠️ PhotoCraft Companion requis (obligatoire)

<img width="1254" height="1254" alt="PhotoCraft _ puissance IA, liberté créative" src="https://github.com/user-attachments/assets/743d8b17-1104-417c-86c5-a0acfb75d999" />

Ce plugin **ne fonctionne pas** avec le PhotoCraft Companion d'origine (v2.2.6 standard). Vous devez impérativement utiliser le **Companion modifié** qui inclut le support de `AiTask::NoiseReduction`.

- **Dépôt du Companion modifié** : https://github.com/mohvfx/photocraft-companion-ai-plugins
- **Téléchargement du binaire** : allez dans l'onglet **Releases** du dépôt ci-dessus, ou compilez depuis les sources.
- Sans ce Companion modifié, le plugin ne sera pas reconnu et l'exécution échouera.

---

**English:**
Reduce digital noise and clean images using SCUNet Color Real PSNR. The plugin runs locally through PhotoCraft's native AI engine on CPU.

## Model Weights
- scunet_color_real_psnr.onnx: https://huggingface.co/Heliosoph/scunet-onnx
- scunet_color_real_psnr.onnx.data: https://huggingface.co/Heliosoph/scunet-onnx

**Français:**
Réduit le bruit numérique et nettoie les images avec SCUNet Color Real PSNR. Le plugin s'exécute localement via le moteur IA natif de PhotoCraft sur CPU.

## Liens vers les poids du modèle:
- scunet_color_real_psnr.onnx: https://huggingface.co/Heliosoph/scunet-onnx
- scunet_color_real_psnr.onnx.data: https://huggingface.co/Heliosoph/scunet-onnx

Apache-2.0. ONNX weights are downloaded separately and are not included in the `.pcpl` package.
