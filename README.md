# WiFi Test App

Prototype React Native qui affiche les réseaux Wi‑Fi détectés à proximité et leur niveau de signal. L'écran de test utilise NetInfo pour lire l'état de connexion et react-native-wifi-reborn pour les informations Wi‑Fi.

## Tester sur Android

Prérequis : Node.js 22.11 ou plus récent et un environnement [React Native pour Android](https://reactnative.dev/docs/set-up-your-environment). Utiliser de préférence un appareil Android physique et suivre les demandes d'autorisation du système.

```bash
npm install
npm start
```

Dans un autre terminal, à la racine du dépôt :

```bash
npm run android
```

Le dépôt contient un dossier iOS, mais la parité de la détection Wi‑Fi avec iOS n'est pas établie. `App.tsx` contient l'écran de test et `package.json` la liste des scripts et dépendances.
