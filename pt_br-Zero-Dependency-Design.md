# ⚡ Design Sem Dependências

| Parâmetro | Detalhes técnicos |
| :--- | :--- |
| **Runtime Dependencies** | **Zero Runtime Dependencies** (`fabricloader: >=0.16.9`, `minecraft: >=26.2-`, `java: >=25`) |
| **Fabric API em execução** | **Não necessário** (removido na v1.0.2) |
| **Tamanho do arquivo JAR** | Tamanho mínimo (~528 KB) |
| **Contagem de mods no modpack** | Plug-and-play independente |

---

## 🎯 A filosofia de zero dependências em tempo de execução

Muitos mods de qualidade de vida dependem desnecessariamente de bibliotecas pesadas. O Bed Chat Hider alcança funcionalidade completa usando apenas classes de interface gráfica vanilla do Minecraft e pontos de entrada padrão do Fabric Loader:
1. **Zero conflitos de versão**: Sem travamentos causados por versões incompatíveis de submódulos da Fabric API.
2. **Carregamento instantâneo**: Zero atraso na resolução do gráfico de dependências durante a inicialização do cliente.
3. **Compatibilidade universal com modpacks**: Pode ser inserido em qualquer cliente, independentemente das versões dos frameworks de mod instalados.

---

*Páginas relacionadas*: [[Início|pt_br-Home]] | [[Compatibilidade de Versões|pt_br-Version-Compatibility]] | [[Configuração de Desenvolvedor e Compilação|pt_br-Developer-Setup-and-Building]]
