# Lume para Windows

Explorador de arquivos portátil com abas, dois painéis, busca no PC e navegação em ZIPs.

**Versão estável [2.18.0](https://github.com/lucascaetano/Lume-Downloads/releases/tag/v2.18.0)** · Retomada segura de transferências pendentes, diagnóstico de arquivos em uso e melhorias em conflitos, andamento, busca e prévia.

## [Baixar Lume.exe](https://github.com/lucascaetano/Lume-Downloads/releases/latest/download/Lume.exe) · [Baixar ZIP portátil](https://github.com/lucascaetano/Lume-Downloads/releases/latest/download/Lume-portatil.zip)

O **Lume.exe** abre direto, sem instalação. O **ZIP portátil** inclui o mesmo executável, o guia de uso, a licença dos ícones Lucide e o arquivo SHA-256. Extraia o ZIP antes de abrir o aplicativo.

Compatível com Windows 11 ou Windows 10 com .NET Framework 4.8.

### Atualizar o Lume

A partir da **2.1.1**, o Lume consulta o GitHub em segundo plano ao abrir no perfil habitual. Se houver uma versão estável mais recente, clique em **Atualizar** ao lado das abas ou em **×** para dispensar o aviso até a próxima abertura. Também é possível usar **Atualizações** na barra lateral.

O download só começa ao confirmar **Atualizar e reiniciar**. O Lume confere o SHA-256 e a versão do executável, guarda um backup `.bak` na pasta atual e reinicia. Suas preferências são mantidas. A restauração das abas depende da configuração de sessão.

- **Na 2.1.0 ou 2.1.1**, clique em **Atualizações** na barra lateral. Se a consulta falhar, use o download direto acima. A partir da **2.1.2**, o Lume usa o arquivo SHA-256 da publicação para identificar a versão mais recente, inclusive em redes onde a cota de consultas da API do GitHub se esgotou.
- **Na 2.0.2 e anteriores**, feche o Lume e substitua apenas **Lume.exe** na pasta atual. Suas preferências serão mantidas.

[Notas da versão mais recente](https://github.com/lucascaetano/Lume-Downloads/releases/latest) · [Histórico de versões](https://github.com/lucascaetano/Lume-Downloads/releases) · [SHA-256 do executável](https://github.com/lucascaetano/Lume-Downloads/releases/latest/download/Lume.exe.sha256)

### Conferir o download

Na pasta do arquivo, execute `Get-FileHash .\Lume.exe -Algorithm SHA256` no PowerShell e compare o resultado com o SHA-256 da mesma versão. O executável não tem assinatura digital de editor.

| [Arquivo da versão 2.18.0](https://github.com/lucascaetano/Lume-Downloads/releases/tag/v2.18.0) | SHA-256 |
|---|---|
| [Lume.exe](https://github.com/lucascaetano/Lume-Downloads/releases/download/v2.18.0/Lume.exe) | `67E130AD0F1952F17CE493B5098139D3899FF41BE7169C1AD5960685597C6B5B` |
| [Lume-portatil.zip](https://github.com/lucascaetano/Lume-Downloads/releases/download/v2.18.0/Lume-portatil.zip) | `2758698BB7914C7F7B639FE77769D05F2CC37581760400B5C7CCD947947E7F03` |
