# Tutorial — Refatoração de Busca e Estatísticas (Frente 4)

Este guia apresenta o passo a passo completo para separar o módulo de **Busca** e **Estatísticas**, levando os filtros e contagens diretamente para o banco de dados com **Spring Data JPA**.

---

## ⚠️ Atenção Antes de Começar: Arquivos Excluídos

Para separar melhor as responsabilidades da Frente 4, **exclua os dois arquivos antigos** antes de iniciar as alterações:

* `src/main/java/lequedevagas/demo/controller/BuscaEstatisticasController.java`
* `src/main/java/lequedevagas/demo/service/BuscaEstatisticasService.java`

*(Opcional: caso não utilize mais o `EstatisticaRespostaDTO.java`, ele também pode ser removido, pois o novo endpoint de estatísticas retorna um `Map<String, Object>` dinâmico.)*

---

## Visão Geral do Fluxo

A partir de agora, cada responsabilidade tem sua própria Controller e Service, consumindo consultas otimizadas no `VagaRepository`:

* **Busca:** `BuscaController` → `BuscaService` → `VagaRepository.buscar(...)`
* **Estatísticas:** `EstatisticasController` → `EstatisticasService` → `VagaRepository` (`count`, `countByAceitaInicianteTrue`, `contarPorArea`, `contarPorSenioridade`, `contarPorEmpresa`)

---

## Passo 1: Criar o DTO de Contagem

Crie o record `ContagemDTO` para receber o resultado agrupado (`GROUP BY`) diretamente das consultas JPQL do banco de dados.

**Arquivo:** `src/main/java/lequedevagas/demo/dto/estatistica/ContagemDTO.java`

```java
package lequedevagas.demo.dto.estatistica;

public record ContagemDTO(String chave, Long total) { }
```

---

## Passo 2: Fluxo de Busca (Controller → Service)

### 2.1. Criar `BuscaController`

Expõe a rota `GET /vagas/busca` com parâmetros opcionais e validação de tamanho (`@Size`) habilitada pela anotação `@Validated` na classe.

**Arquivo:** `src/main/java/lequedevagas/demo/controller/BuscaController.java`

```java
package lequedevagas.demo.controller;

import jakarta.validation.constraints.Size;
import lequedevagas.demo.dto.vaga.VagaRespostaDTO;
import lequedevagas.demo.service.BuscaService;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping("/vagas")
@Validated
public class BuscaController {

    private final BuscaService buscaService;

    public BuscaController(BuscaService buscaService) {
        this.buscaService = buscaService;
    }

    @GetMapping("/busca")
    public List<VagaRespostaDTO> buscar(
            @RequestParam(required = false)
            @Size(max = 60, message = "a área passa de 60 caracteres")
            String area,
            @RequestParam(required = false)
            @Size(max = 60, message = "a senioridade passa de 60 caracteres")
            String senioridade,
            @RequestParam(required = false)
            Boolean aceitaIniciante,
            @RequestParam(required = false)
            @Size(max = 60, message = "a empresa passa de 60 caracteres")
            String empresa,
            @RequestParam(required = false)
            @Size(max = 40, message = "a tecnologia passa de 40 caracteres")
            String tecnologia) {
        return buscaService.buscar(area, senioridade, aceitaIniciante, empresa, tecnologia);
    }
}
```

### 2.2. Criar `BuscaService`

Recebe os filtros da controller, delega a consulta ao `VagaRepository` e converte as entidades encontradas em `VagaRespostaDTO`.

**Arquivo:** `src/main/java/lequedevagas/demo/service/BuscaService.java`

```java
package lequedevagas.demo.service;

import lequedevagas.demo.dto.vaga.VagaRespostaDTO;
import lequedevagas.demo.repository.VagaRepository;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class BuscaService {

    private final VagaRepository vagaRepository;

    public BuscaService(VagaRepository vagaRepository) {
        this.vagaRepository = vagaRepository;
    }

    public List<VagaRespostaDTO> buscar(String area, String senioridade, Boolean aceitaIniciante,
                                        String empresa, String tecnologia) {
        return vagaRepository.buscar(area, senioridade, aceitaIniciante, empresa, tecnologia).stream()
                .map(VagaRespostaDTO::fromModel)
                .toList();
    }
}
```

---

## Passo 3: Fluxo de Estatísticas (Controller → Service)

### 3.1. Criar `EstatisticasController`

Expõe a rota `GET /estatisticas` retornando o resumo consolidado do catálogo de vagas.

**Arquivo:** `src/main/java/lequedevagas/demo/controller/EstatisticasController.java`

```java
package lequedevagas.demo.controller;

import lequedevagas.demo.service.EstatisticasService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
public class EstatisticasController {

    private final EstatisticasService estatisticasService;

    public EstatisticasController(EstatisticasService estatisticasService) {
        this.estatisticasService = estatisticasService;
    }

    @GetMapping("/estatisticas")
    public Map<String, Object> resumo() {
        return estatisticasService.resumo();
    }
}
```

### 3.2. Criar `EstatisticasService`

Chama os métodos de contagem diretamente no banco e organiza o retorno em um `LinkedHashMap` para preservar a ordem alfabética vinda do `ORDER BY` das consultas.

**Arquivo:** `src/main/java/lequedevagas/demo/service/EstatisticasService.java`

```java
package lequedevagas.demo.service;

import lequedevagas.demo.dto.estatistica.ContagemDTO;
import lequedevagas.demo.repository.VagaRepository;
import org.springframework.stereotype.Service;

import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

@Service
public class EstatisticasService {

    private final VagaRepository vagaRepository;

    public EstatisticasService(VagaRepository vagaRepository) {
        this.vagaRepository = vagaRepository;
    }

    public Map<String, Object> resumo() {
        Map<String, Object> resumo = new LinkedHashMap<>();
        resumo.put("totalDeVagas", vagaRepository.count());
        resumo.put("aceitamIniciante", vagaRepository.countByAceitaInicianteTrue());
        resumo.put("porArea", comoMapa(vagaRepository.contarPorArea()));
        resumo.put("porSenioridade", comoMapa(vagaRepository.contarPorSenioridade()));
        resumo.put("porEmpresa", comoMapa(vagaRepository.contarPorEmpresa()));
        return resumo;
    }

    // LinkedHashMap: garante que as chaves saiam na mesma ordem do "order by" da consulta.
    private Map<String, Long> comoMapa(List<ContagemDTO> contagens) {
        Map<String, Long> mapa = new LinkedHashMap<>();
        contagens.forEach(c -> mapa.put(c.chave(), c.total()));
        return mapa;
    }
}
```

---

## Passo 4: Adicionar os Métodos Chamados no `VagaRepository`

Considerando que o `VagaRepository` já existe no projeto (estendendo `JpaRepository<Vaga, Long>`), adicione apenas os métodos abaixo, que são os utilizados por `BuscaService` e `EstatisticasService`:

> **Nota:** O método `vagaRepository.count()`, usado em `EstatisticasService`, já é herdado automaticamente do `JpaRepository` e não precisa ser declarado.

**Arquivo:** `src/main/java/lequedevagas/demo/repository/VagaRepository.java`

### Imports necessários para os novos métodos
```java
import lequedevagas.demo.dto.estatistica.ContagemDTO;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
```

### 4.1. Método chamado pela `BuscaService`
Usa `@EntityGraph` para carregar `empresa` e `tecnologias` no mesmo `SELECT` (evitando N+1) e `@Query` com filtros opcionais (`:param is null or ...`):

```java
    @EntityGraph(attributePaths = {"empresa", "tecnologias"})
    @Query("""
            select v from Vaga v
            where (:area is null or lower(v.area) = lower(cast(:area as String)))
              and (:senioridade is null or lower(v.senioridade) = lower(cast(:senioridade as String)))
              and (:aceitaIniciante is null or v.aceitaIniciante = :aceitaIniciante)
              and (:empresa is null or v.empresa.slug = :empresa)
              and (:tecnologia is null or exists (
                    select t from v.tecnologias t
                    where lower(t.nome) = lower(cast(:tecnologia as String))))
            order by v.id
            """)
    List<Vaga> buscar(@Param("area") String area,
                      @Param("senioridade") String senioridade,
                      @Param("aceitaIniciante") Boolean aceitaIniciante,
                      @Param("empresa") String empresa,
                      @Param("tecnologia") String tecnologia);
```

### 4.2. Métodos chamados pela `EstatisticasService`
Delegam o `COUNT` e o `GROUP BY` para o PostgreSQL, instanciando `ContagemDTO` diretamente na consulta JPQL:

```java
    long countByAceitaInicianteTrue();

    @Query("""
            select new lequedevagas.demo.dto.estatistica.ContagemDTO(v.area, count(v))
            from Vaga v
            group by v.area
            order by v.area
            """)
    List<ContagemDTO> contarPorArea();

    @Query("""
            select new lequedevagas.demo.dto.estatistica.ContagemDTO(v.senioridade, count(v))
            from Vaga v
            group by v.senioridade
            order by v.senioridade
            """)
    List<ContagemDTO> contarPorSenioridade();

    @Query("""
            select new lequedevagas.demo.dto.estatistica.ContagemDTO(v.empresa.slug, count(v))
            from Vaga v
            group by v.empresa.slug
            order by v.empresa.slug
            """)
    List<ContagemDTO> contarPorEmpresa();
```

---

## Passo 5: Testes Rápidos (`.http`)

Após subir a aplicação, valide os dois novos fluxos:

```http
### Buscar vagas com filtros combinados
GET http://localhost:8080/vagas/busca?area=Back-end&tecnologia=Java&aceitaIniciante=true

### Buscar vagas por slug da empresa
GET http://localhost:8080/vagas/busca?empresa=tech-inclusiva

### Consultar estatísticas agrupadas no banco
GET http://localhost:8080/estatisticas
```