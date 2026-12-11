---
title: "TypeScript 7.1 RC adiciona suporte a WebAssembly"
description: "A RC do TypeScript 7.1 traz WebAssembly experimental, uma opção para imports dinâmicos e melhorias nas APIs."
lastUpdated: 2026-12-04
sidebar:
    hidden: true
head:
    - tag: meta
      attrs:
          property: article:published_time
          content: '2026-12-04'
---

**Publicado:** 2026-12-04

A Microsoft lançou a versão candidata do TypeScript 7.1 em 4 de dezembro de 2026. Instalação:

```shell
npm install -D typescript@rc
```

## O que mudou

* O pacote experimental `@typescript/typescript-wasip1-wasm` inclui `lib/tsc.wasm` para navegadores e ambientes WASI.
* A nova opção `--disableDynamicImportExtensionRewriting` desativa o auxiliar de execução que reescreve caminhos de imports dinâmicos não literais quando `--rewriteRelativeImportExtensions` está habilitada. Desenvolvedores ou ferramentas devem então garantir a resolução correta dos caminhos.
* As APIs nativas e os content mappers receberam melhorias, assim como a velocidade de compilação e o uso de memória.

## Disponibilidade

Esta é uma versão candidata, não estável. Verifique a compatibilidade antes de adotá-la.

## Fonte

Leia o anúncio oficial: [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).
