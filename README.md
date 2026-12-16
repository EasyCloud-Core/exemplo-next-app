# Exemplo Next.js

Detectado como runtime `next` por causa da dependência `next` no
`package.json` — a listagem de arquivos sozinha não distingue isto de um
worker Node.

O Dockerfile gerado é multi-stage: a imagem final não carrega toolchain de
build nem devDependencies. Porta 3000.
