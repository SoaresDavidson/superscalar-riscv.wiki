# Rename / Dispatch (Renomeação e Despacho)

Mapeia os registradores arquiteturais em registradores físicos e insere as instruções nas filas de execução.

> Etapa que **só existe se o núcleo for fora de ordem** — decisão ainda em aberto, ver [[Pipeline-Control]].

## Objetivo

Eliminar as dependências falsas (WAR e WAW) para que instruções independentes possam executar em qualquer ordem.

---
## Estapa de dispatch
#### Funções
1. Renomear registradores
2. Alocar uma entrada no ROB
3. Aloca Reservation Station 
4. Obtém valores/tags        
5. Roteia instrução 
> 1 e 2 só precisa caso as instruções sejam feitas fora de ordem

#### Register Rename
