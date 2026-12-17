# Nicho

**Organize os atalhos da área de trabalho do Windows em gavetas.** Abra cada uma com um clique no título, passe o mouse sobre ela ou deixe seus atalhos sempre à vista.

[**Baixar o Nicho 1.0.2 para Windows x64**](https://github.com/dev-davidandrade/nicho/releases/download/v1.0.2/Nicho-Setup-1.0.2.exe) · [Verificar o download](#verificar-o-download) · [Manual](MANUAL.md) · [Histórico](CHANGELOG.md)

| Gaveta recolhida | Gaveta aberta |
| :--- | :--- |
| ![Barra recolhida da gaveta Ferramentas](imagens/recolhida.png) | ![Gaveta aberta com quatro atalhos de exemplo](imagens/aberta.png) |

## Primeiros passos

1. Execute o instalador e escolha a pasta. O destino padrão é `C:\ProgramData\Nicho`.
2. Arraste seus atalhos para a primeira gaveta. Use o botão **+** para escolher arquivos.
3. Abra **… → Personalizar** para escolher o título, a cor e a direção de abertura.
4. Para criar outra gaveta, clique com o botão direito em um espaço vazio do desktop e selecione **Nova caixa do Nicho**. No Windows 11, a opção pode estar em **Mostrar mais opções**.

## Do seu jeito

- Em **Personalizar → Interação**, escolha como abrir e fechar cada gaveta.
- Escolha a posição do título e a opacidade do fundo e do texto separadamente.
- Arraste os ícones para reorganizar a fila. Arraste as bordas para redimensionar.
- Ajuste a duração das animações ou desative-as.
- Copie a aparência e o comportamento de uma gaveta para as demais com confirmação.

<details>
<summary>Ver o painel de personalização</summary>

![Opções de personalização do Nicho](imagens/personalizar.png)

</details>

## Verificar o download

Use a [versão oficial](https://github.com/dev-davidandrade/nicho/releases/tag/v1.0.2). O instalador 1.0.2 não tem assinatura digital. Na pasta do download, execute no PowerShell.

```powershell
Get-FileHash .\Nicho-Setup-1.0.2.exe -Algorithm SHA256
```

Compare o resultado com o [arquivo de verificação](https://github.com/dev-davidandrade/nicho/releases/download/v1.0.2/SHA256SUMS.txt). Se os valores forem diferentes, não execute o arquivo.

## Suporte e uso

Testado em Windows 11 x64. [Relate um problema ou sugira uma melhoria](https://github.com/dev-davidandrade/nicho/issues/new). Ao enviar uma captura, oculte nomes pessoais e caminhos privados.

**David Daniel** · [@dev-davidandrade](https://github.com/dev-davidandrade)

Software gratuito de código fechado para uso pessoal e profissional. A revenda e a distribuição de versões modificadas sem autorização são proibidas. Consulte os [termos de uso](LICENSE.txt).
