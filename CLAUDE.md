# CLAUDE.md — obs-face-props-plugin

Filtre vidéo OBS « Face Props » : lunettes / chapeau qui suivent le visage. Destiné à être donné à
quelqu'un (Mac et Windows) qui installe simplement le `.pkg` / `.zip` de la page Releases.

## Architecture

- `src/yunet.cpp` : détecteur YuNet (OpenCV Zoo, entrée fixe 640×640, BGR 0–255, sorties cls/obj/bbox/kps
  aux pas 8/16/32, NMS IoU 0,3). Points : œil gauche, œil droit (dans l'image), nez, coins de la bouche.
- `src/face-props-filter.cpp` : rendu de la source, copie réduite (≤ 640 px) via texrender + stagesurface
  lue avec une image de retard, détection dans un thread, accessoires dessinés orientés selon les yeux.
  Placement (en distances inter-yeux) dans `kProps` : réglé sur un portrait de test.
- `data/props/*.png` : accessoires par défaut ; `data/models/` : modèle YuNet.

## Pièges déjà rencontrés (ne pas les redécouvrir)

- **ONNX Runtime vient du paquet NuGet** `Microsoft.ML.OnnxRuntime` (cmake/onnxruntime.cmake) :
  le dépôt GitHub microsoft/onnxruntime renvoyait 404. Version 1.20.1 → **macOS 13.3 minimum**.
- **macOS** : les dylibs arm64/x64 sont fusionnées par `lipo`, qui retire la signature → re-signer ad hoc
  (execute_process séparés, plusieurs COMMAND = pipeline parallèle). La dylib est copiée dans
  `Contents/Frameworks` en **POST_BUILD** : copiée comme ressource, Xcode la passe à `strip` et casse la signature.
- **Windows** : `onnxruntime.dll` chargée en différé (`/DELAYLOAD`) depuis le dossier du plugin, avec
  `ORT_API_MANUAL_INIT` — System32 contient une vieille onnxruntime.dll. `NOMINMAX` obligatoire.
- **Build local hors CI** : le numéro de build est vide → `printf 0 > cmake/.CMakeBuildNumber` avant `cmake --preset macos`.
- **CI** : Linux retiré (non pris en charge), vérification de format retirée (pas de clang-format/gersemi).
  Un tag `X.Y.Z` crée une release **brouillon** avec les binaires ; une release faite à la main ne contient que les sources.
- **gh** : le compte GitHub s'appelle `patwave` (ex-`patricecolet`) ; le jeton a le scope `workflow`.

## Tester sur ce Mac

```sh
cmake --build --preset macos
rm -rf ~/Library/Application\ Support/obs-studio/plugins/obs-face-props.plugin
cp -R build_macos/RelWithDebInfo/obs-face-props.plugin ~/Library/Application\ Support/obs-studio/plugins/
```
Puis relancer OBS. Journal : `~/Library/Application Support/obs-studio/logs/` (chercher `[obs-face-props]`).
L'utilisateur teste les versions publiées : toujours pousser et confirmer « poussé, en ligne ».

## État au 2026-11-29

- Mac : compilé, testé et validé dans OBS 32.0.4 par l'utilisateur.
- Windows : premier échec CI (min/max) corrigé par NOMINMAX, en attente de confirmation CI ; jamais testé sur une vraie machine.
- À faire : quand la CI de `main` est verte → `git tag 0.1.0 && git push origin 0.1.0`, attendre la CI,
  puis publier la release brouillon (`gh release edit 0.1.0 --draft=false`).
- L'utilisateur a créé à la main une release « faceprop » (tag `faceprop`, sources seules) : proposer de la
  supprimer (avec son accord) une fois la 0.1.0 publiée.
