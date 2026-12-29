# Petróleo em Disputa

**Site:** https://rodsantosmartins.github.io/Petroleo-em-disputa/

Painel sobre três disputas que definem quanto da receita do petróleo fica com o Estado do Rio de Janeiro:

- **Lei 12.734/2012**: redistribuição dos royalties e da participação especial (ADI 4917), com projeção da perda do ERJ até 2055.
- **Lei 12.858/2013**: vinculação de royalties à educação e à saúde (ADI 6277).
- **Depósitos judiciais de PE**: participação especial de Tupi, Tartaruga Verde e Berbigão/Sururu retida em juízo.

A guia **Metodologia** reúne o método, o download das três notas metodológicas e os relatórios gerenciais (PDF). O painel de premissas permite escolher a projeção-base (Painel ANP, padrão, ou a Projeção SEFAZ-RJ, publicada no site [Projeção de Receitas](https://rodsantosmartins.github.io/Projecao-Receitas-RPE/), versão 40) e simular outros valores de Brent, câmbio e produção; com premissas simuladas, os relatórios seguem o cenário escolhido e as notas saem com um anexo de resultados desse cenário. O menu **Outros painéis**, no cabeçalho, leva aos painéis da [Projeção de Receitas](https://rodsantosmartins.github.io/Projecao-Receitas-RPE/), do [Brent de equilíbrio do Rioprevidência](https://rodsantosmartins.github.io/Fronteira-de-Equilibro-Rioprevidencia/) e da [securitização de royalties](https://rodsantosmartins.github.io/Securitizacao-Delaware/).

**Autores:** Rodrigo Martins e Sarah Toledo.

## Como publicar no GitHub Pages

1. Envie o conteúdo desta pasta para a raiz do repositório (`index.html`, `.nojekyll`, `.gitignore`, `README.md`, `LICENSE`, `CITATION.cff`).
2. No repositório, abra **Settings → Pages**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`, e salve.
3. O endereço do site aparece na mesma página depois de um ou dois minutos.

## Observações

- O site é um único arquivo HTML. Dados, fontes e as notas metodológicas em PDF estão dentro dele, e nenhum servidor é necessário.
- O relatório gerencial e o anexo das notas usam as bibliotecas pdfmake e pdf-lib, carregadas do jsDelivr no primeiro clique. Por isso, precisam de internet.
- Para atualizar, substitua o `index.html` pela nova versão do painel e, no `CITATION.cff`, atualize `version` e `date-released`.

## Fonte do modelo de longo prazo

MARTINS, Rodrigo Santos. *Sustentabilidade fiscal em contextos de riquezas temporárias*: royalties e seus impactos na gestão pública e nas condições de vida da população em municípios fluminenses (2000–2025). Tese (Doutorado em População, Território e Estatísticas Públicas) – Escola Nacional de Ciências Estatísticas, Instituto Brasileiro de Geografia e Estatística, Rio de Janeiro, 2027. Inédita.

## Como citar

MARTINS, Rodrigo; TOLEDO, Sarah. *Petróleo em Disputa*: royalties e participação especial do Estado do Rio de Janeiro. Versão 35. Rio de Janeiro, 2026. Disponível em: https://rodsantosmartins.github.io/Petroleo-em-disputa/. Acesso em: dd mmm. aaaa.

O arquivo `CITATION.cff` traz os mesmos dados no formato que o GitHub lê: o botão **Cite this repository** aparece na página do repositório.

## Licença

Conteúdo licenciado sob a [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br). Pode ser copiado, adaptado e redistribuído, inclusive para fins comerciais, desde que seja citada a autoria (Rodrigo Martins e Sarah Toledo) e indicado se houve alterações. Veja o arquivo `LICENSE`.
