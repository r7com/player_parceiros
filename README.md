## Player de Parceiros

Este documento contém as informações necessárias para o entendimento de como o comercial utilizar e disponibilizar o bloco publicidade de vídeo para os parceiros.

## 1. Script do Bloco de Vídeo
O bloco de vídeo será colocado na página dos parceiros através de um script, nesse script poderá ser colocada uma tag específica para a publicidade de vídeo disponibilizada pelo comercial.

### Exemplo de Script

```sh
<script type="module" src="https://assets.r7.com/cda-ad-player/cda-ad-player/cda-ad-player.esm.js"></script>
<cda-ad-player ad-hash="/124319096/external/ad_rule_samples"></cda-ad-player>
```

No atributo `ad-hash=` a equipe do comercial deve adicionar a tag referente a publicidade de vídeo configurada por eles.

### Customização de atributos

| Atributo          | Descrição            | Tipo | Valor Padrão | Obrigatório |
| ----------------- | -------------------- | ---- | ----------- | ---------- |
| `ad-hash`         | Hash da publicidade  | string | undefined | Sim |
| `custom-id`       | ID da publicidade    | string | undefined | Não |
| `custom-pos`      | Pos da publicidade   | string | undefined | Não |
| `position`        | Posicionamento do player. Caso centered, é necessário definir um container com position: relative  e aspect-ratio: 16/9 onde será renderizado o player.  | “centered” ou “default” | default | Não |

Exemplo com player centralizado, os estilos do container podem ser personalizados, desde que tenham position: relative e aspect-ratio: 16/9:

```sh
<body>
  <script type="module" src="https://assets.r7.com/cda-ad-player/cda-ad-player/cda-ad-player.esm.js"></script>
  <cda-ad-player ad-hash="/124319096/external/ad_rule_samples"></cda-ad-player>
</body>
```
## 2. Regras de exibição do bloco

> *No script precisa conseguir inserir um bloco de anúncio específico<br>
> *O bloco deve ser posicionado no lado inferior direito<br>
> *O vídeo deve iniciar com o autoplay mutado<br>
> *O bloco deve ter um botão fechar<br>
> *Caso não tenha publicidade, o bloco não deve ser exibido<br>
> *Ao finalizar o vídeo, o bloco deve ser fechado automaticamente<br>

## 3. Exibição do Bloco

### Desktop

![image](https://raw.githubusercontent.com/r7com/player_parceiros/refs/heads/main/image-20240827-221820.png)

### Mobile

![image](https://raw.githubusercontent.com/r7com/player_parceiros/refs/heads/main/image-20240827-222911.png)

