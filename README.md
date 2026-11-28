# Vigeum — agent Kubernetes

Image de conteneur de l'agent d'inventaire **Vigeum** pour Kubernetes : `ghcr.io/lerm-devops/vigeum-agent`.

L'agent tourne en CronJob, **en lecture seule** sur le cluster. Il remonte à votre espace Vigeum
l'inventaire des nœuds, des workloads et des images de conteneurs. Il n'exécute aucune commande dans
les pods et ne lit aucun Secret applicatif.

## Installation

Ne déployez pas cette image à la main : utilisez la commande fournie par votre console Vigeum,
**Enrôlement d'agents → Kubernetes** (manifeste ou chart Helm). Elle crée le ConfigMap de
configuration et le Secret d'enrôlement, puis applique le manifeste avec la version d'image adaptée.

## Tags

- `X.Y.Z` : version exacte (recommandé, c'est ce que fixe le manifeste) ;
- `X.Y` : dernière version corrective de la série.

Plateformes : `linux/amd64`, `linux/arm64`.

## Vérifier la signature

Chaque image est signée sans clé (Sigstore / cosign) par le workflow de publication, vérifiable avec cosign 3 :

```sh
cosign verify ghcr.io/lerm-devops/vigeum-agent:X.Y.Z \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/lerm-devops/vigeum/\.github/workflows/image-publish\.yml@refs/tags/v'
```

## Support

Contactez le support depuis votre console Vigeum. Ce dépôt ne contient que cette page : le code
source de l'agent n'y est pas publié.

Licence : propriétaire.
