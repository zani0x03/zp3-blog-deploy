# zp3-blog-deploy

Versão em produção do blog [zani0x03.dev.br](https://zani0x03.dev.br), no cluster `srv-deb`.

Este repositório guarda **só** a tag da imagem do blog (`values.yaml`, `image.tag`), que é o SHA de um commit do `main` de [zani0x03.github.io](https://github.com/zani0x03/zani0x03.github.io).

- **Quem escreve**: o job `deploy` do workflow `build` do blog, autor `zp3-blog-ci`, com o GitHub App `zp3-blog-deploy`. O App só está instalado aqui e só tem `Contents`.
- **Quem lê**: o ArgoCD (Application `blog`, projeto `blog`). Ele junta este `values.yaml` com o chart do blog, que fica no repositório GitOps do cluster.
- **O que um valor daqui consegue mudar**: só a tag. O repositório da imagem, os hostnames, a rede e os headers são fixos no chart, e o chart recusa uma tag que não seja um SHA de 40 caracteres hexadecimais.
- **Rollback**: reverter o último commit daqui (`git revert HEAD && git push`). O ArgoCD aplica a tag anterior em poucos minutos.

Sem workflows neste repositório, de propósito.
