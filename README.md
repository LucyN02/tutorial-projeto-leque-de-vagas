# Tutorial — Frente 3: Pessoa e Candidatura (JPA + PostgreSQL)

Este guia detalha o passo a passo completo para implementar a **Frente 3 (Pessoa e Candidatura)** de ponta a ponta, conectada ao PostgreSQL com relacionamentos JPA, transações em lote (`@Transactional`) e carga inicial em SQL.

---

## Visão Geral do Fluxo

* **Pessoa:** `PessoaController` → `PessoaService` → `PessoaRepository`
* **Candidatura:** `CandidaturaController` → `CandidaturaService` → `CandidaturaRepository` (com validação em `PessoaRepository` e `VagaRepository`)

---

## Passo 1: Entidades e Relacionamentos (`model/`)

### 1.1. Criar/Atualizar `Pessoa.java`

Define a tabela `pessoa` com `email` obrigatório e único no banco (`unique = true`).

**Arquivo:** `src/main/java/lequedevagas/demo/model/Pessoa.java`

```java
package lequedevagas.demo.model;

import jakarta.persistence.*;

@Entity
public class Pessoa {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String nome;

    @Column(nullable = false, unique = true)
    private String email;

    private String areaInteresse;

    private String senioridade;

    protected Pessoa() { }

    public Pessoa(String nome, String email, String area, String senioridade) {
        trocarDados(nome, email, area, senioridade);
    }

    public void trocarDados(String nome, String email, String area, String senioridade) {
        this.nome = nome;
        this.email = email;
        this.areaInteresse = area;
        this.senioridade = senioridade;
    }

    public Long id() { return id; }
    public String nome() { return nome; }
    public String email() { return email; }
    public String area() { return areaInteresse; }
    public String senioridade() { return senioridade; }
}
```

### 1.2. Criar/Atualizar `Candidatura.java`

Define a tabela `candidatura` com dois relacionamentos `@ManyToOne(fetch = FetchType.LAZY)` (`pessoa_id` e `vaga_id`) e uma **restrição única composta** (`uk_candidatura_pessoa_vaga`) para impedir que a mesma pessoa se candidate duas vezes à mesma vaga.

**Arquivo:** `src/main/java/lequedevagas/demo/model/Candidatura.java`

```java
package lequedevagas.demo.model;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(uniqueConstraints = @UniqueConstraint(
        name = "uk_candidatura_pessoa_vaga", columnNames = {"pessoa_id", "vaga_id"}))
public class Candidatura {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "pessoa_id", nullable = false)
    private Pessoa pessoa;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "vaga_id", nullable = false)
    private Vaga vaga;

    @Column(nullable = false)
    private LocalDateTime criadaEm;

    protected Candidatura() { }

    public Candidatura(Pessoa pessoa, Vaga vaga) {
        this.pessoa = pessoa;
        this.vaga = vaga;
        this.criadaEm = LocalDateTime.now();
    }

    public Long id() { return id; }
    public Pessoa pessoa() { return pessoa; }
    public Vaga vaga() { return vaga; }
    public LocalDateTime criadaEm() { return criadaEm; }
}
```

---

## Passo 2: DTOs (`dto/pessoa/` e `dto/candidatura/`)

### 2.1. `PessoaRequisicaoDTO.java`

**Arquivo:** `src/main/java/lequedevagas/demo/dto/pessoa/PessoaRequisicaoDTO.java`

```java
package lequedevagas.demo.dto.pessoa;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;

public record PessoaRequisicaoDTO(
    @NotBlank(message = "Nome obrigatório") String nome,
    @NotBlank(message = "E-mail é obrigatório") @Email(message = "Informe um e-mail válido") String email,
    @NotBlank(message = "Telefone é obrigatório") String telefone,
    @NotBlank(message = "Cidade é obrigatória") String cidade,
    @NotBlank(message = "Área de interesse é obrigatória") String areaInteresse,
    @NotBlank(message = "Senioridade é obrigatória") String senioridade
) {}
```

### 2.2. `PessoaRespostaDTO.java`

**Arquivo:** `src/main/java/lequedevagas/demo/dto/pessoa/PessoaRespostaDTO.java`

```java
package lequedevagas.demo.dto.pessoa;

import lequedevagas.demo.model.Pessoa;

public record PessoaRespostaDTO(
    Long id,
    String nome,
    String email,
    String areaInteresse,
    String senioridade
) {
    public static PessoaRespostaDTO fromModel(Pessoa pessoa) {
        return new PessoaRespostaDTO(
            pessoa.id(),
            pessoa.nome(),
            pessoa.email(),
            pessoa.area(),
            pessoa.senioridade()
        );
    }
}
```

### 2.3. `CandidaturaRequisicaoDTO.java`

**Arquivo:** `src/main/java/lequedevagas/demo/dto/candidatura/CandidaturaRequisicaoDTO.java`

```java
package lequedevagas.demo.dto.candidatura;

import jakarta.validation.constraints.NotNull;

public record CandidaturaRequisicaoDTO(
    @NotNull(message = "a vaga é obrigatória") Long vagaId
) {}
```

### 2.4. `LoteDeCandidaturasDTO.java`

Valida uma lista de 1 a 10 vagas sem elementos nulos para candidatura em lote.

**Arquivo:** `src/main/java/lequedevagas/demo/dto/candidatura/LoteDeCandidaturasDTO.java`

```java
package lequedevagas.demo.dto.candidatura;

import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

import java.util.List;

public record LoteDeCandidaturasDTO(
        @NotEmpty(message = "informe ao menos uma vaga")
        @Size(max = 10, message = "no máximo 10 vagas por vez")
        List<@NotNull(message = "vaga nula na lista") Long> vagaIds
) { }
```

### 2.5. `CandidaturaRespostaDTO.java`

> **Nota:** Se na sua classe `Vaga` e `Empresa` os métodos de leitura forem sem `get` (`id()`, `titulo()`, `empresa().slug()`), ajuste as chamadas abaixo conforme a assinatura da sua entidade.

**Arquivo:** `src/main/java/lequedevagas/demo/dto/candidatura/CandidaturaRespostaDTO.java`

```java
package lequedevagas.demo.dto.candidatura;

import lequedevagas.demo.model.Candidatura;
import java.time.LocalDateTime;

public record CandidaturaRespostaDTO(
    Long id,
    Long vagaId,
    String vagaTitulo,
    String empresaSlug,
    LocalDateTime criadaEm
) {
    public static CandidaturaRespostaDTO fromModel(Candidatura candidatura) {
        return new CandidaturaRespostaDTO(
            candidatura.id(),
            candidatura.vaga().getId(),
            candidatura.vaga().getTitulo(),
            candidatura.vaga().getEmpresa().getSlug(),
            candidatura.criadaEm()
        );
    }
}
```

---

## Passo 3: Repositórios (`repository/`)

### 3.1. `PessoaRepository.java`

**Arquivo:** `src/main/java/lequedevagas/demo/repository/PessoaRepository.java`

```java
package lequedevagas.demo.repository;

import lequedevagas.demo.model.Pessoa;
import org.springframework.data.jpa.repository.JpaRepository;

public interface PessoaRepository extends JpaRepository<Pessoa, Long> {
}
```

### 3.2. `CandidaturaRepository.java`

Usa `@EntityGraph(attributePaths = {"vaga", "vaga.empresa"})` para trazer a vaga e a empresa no mesmo `SELECT` (evitando N+1 e `LazyInitializationException`) e `@Modifying` para remover todas as candidaturas de uma pessoa antes de excluí-la.

**Arquivo:** `src/main/java/lequedevagas/demo/repository/CandidaturaRepository.java`

```java
package lequedevagas.demo.repository;

import lequedevagas.demo.model.Candidatura;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;
import java.util.Optional;

public interface CandidaturaRepository extends JpaRepository<Candidatura, Long> {

    @EntityGraph(attributePaths = {"vaga", "vaga.empresa"})
    List<Candidatura> findByPessoaIdOrderByCriadaEm(Long pessoaId);

    Optional<Candidatura> findByIdAndPessoaId(Long id, Long pessoaId);

    @Modifying
    @Query("delete from Candidatura c where c.pessoa.id = :pessoaId")
    int apagarTodasCandidaturasDaPessoa(@Param("pessoaId") Long pessoaId);
}
```

---

## Passo 4: Services (`service/`)

### 4.1. `PessoaService.java`

Gerencia o CRUD de pessoas. O método `apagar` usa `@Transactional` para garantir que a remoção das candidaturas e a exclusão da pessoa aconteçam na mesma transação (evitando erro de chave estrangeira).

**Arquivo:** `src/main/java/lequedevagas/demo/service/PessoaService.java`

```java
package lequedevagas.demo.service;

import lequedevagas.demo.dto.pessoa.PessoaRequisicaoDTO;
import lequedevagas.demo.dto.pessoa.PessoaRespostaDTO;
import lequedevagas.demo.model.Pessoa;
import lequedevagas.demo.repository.CandidaturaRepository;
import lequedevagas.demo.repository.PessoaRepository;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Optional;

@Service
public class PessoaService {

    private final PessoaRepository pessoaRepository;
    private final CandidaturaRepository candidaturaRepository;

    public PessoaService(PessoaRepository pessoaRepository, CandidaturaRepository candidaturaRepository) {
        this.pessoaRepository = pessoaRepository;
        this.candidaturaRepository = candidaturaRepository;
    }

    public List<PessoaRespostaDTO> listar() {
        return pessoaRepository.findAll(Sort.by("id")).stream()
                .map(PessoaRespostaDTO::fromModel)
                .toList();
    }

    public Optional<PessoaRespostaDTO> buscarPorId(Long id) {
        return pessoaRepository.findById(id).map(PessoaRespostaDTO::fromModel);
    }

    public PessoaRespostaDTO criar(PessoaRequisicaoDTO entrada) {
        Pessoa nova = new Pessoa(
                entrada.nome(), entrada.email(), entrada.areaInteresse(), entrada.senioridade());
        return PessoaRespostaDTO.fromModel(pessoaRepository.save(nova));
    }

    public Optional<PessoaRespostaDTO> trocar(Long id, PessoaRequisicaoDTO nova) {
        return pessoaRepository.findById(id).map(existente -> {
            existente.trocarDados(nova.nome(), nova.email(), nova.areaInteresse(), nova.senioridade());
            return PessoaRespostaDTO.fromModel(pessoaRepository.save(existente));
        });
    }

    @Transactional
    public boolean apagar(Long id) {
        if (!pessoaRepository.existsById(id)) {
            return false;
        }
        candidaturaRepository.apagarTodasCandidaturasDaPessoa(id);
        pessoaRepository.deleteById(id);
        return true;
    }
}
```

### 4.2. `CandidaturaService.java`

Orquestra listagem, candidatura unitária, desistência e **candidatura em lote** (`@Transactional`: se uma vaga da lista não existir, o rollback desfaz todas as gravações do lote — tudo ou nada).

**Arquivo:** `src/main/java/lequedevagas/demo/service/CandidaturaService.java`

```java
package lequedevagas.demo.service;

import lequedevagas.demo.dto.candidatura.CandidaturaRequisicaoDTO;
import lequedevagas.demo.dto.candidatura.CandidaturaRespostaDTO;
import lequedevagas.demo.dto.candidatura.LoteDeCandidaturasDTO;
import lequedevagas.demo.exception.CampoInvalidoException;
import lequedevagas.demo.model.Candidatura;
import lequedevagas.demo.model.Vaga;
import lequedevagas.demo.repository.CandidaturaRepository;
import lequedevagas.demo.repository.PessoaRepository;
import lequedevagas.demo.repository.VagaRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Optional;

@Service
public class CandidaturaService {

    private final CandidaturaRepository candidaturaRepository;
    private final PessoaRepository pessoaRepository;
    private final VagaRepository vagaRepository;

    public CandidaturaService(
        CandidaturaRepository candidaturaRepository,
        PessoaRepository pessoaRepository,
        VagaRepository vagaRepository
    ) {
        this.candidaturaRepository = candidaturaRepository;
        this.pessoaRepository = pessoaRepository;
        this.vagaRepository = vagaRepository;
    }

    public Optional<List<CandidaturaRespostaDTO>> listarDa(Long pessoaId) {
        if (!pessoaRepository.existsById(pessoaId)) {
            return Optional.empty();
        }
        return Optional.of(candidaturaRepository.findByPessoaIdOrderByCriadaEm(pessoaId).stream()
                .map(CandidaturaRespostaDTO::fromModel)
                .toList());
    }

    public Optional<CandidaturaRespostaDTO> candidatar(Long pessoaId, CandidaturaRequisicaoDTO entrada) {
        return pessoaRepository.findById(pessoaId).map(pessoa -> {
            Vaga vaga = vagaRepository.findById(entrada.vagaId())
                    .orElseThrow(() -> new CampoInvalidoException("vagaId", "não existe a vaga " + entrada.vagaId()));
            return CandidaturaRespostaDTO.fromModel(candidaturaRepository.save(new Candidatura(pessoa, vaga)));
        });
    }

    @Transactional
    public Optional<List<CandidaturaRespostaDTO>> candidatarEmLote(Long pessoaId, LoteDeCandidaturasDTO lote) {
        return pessoaRepository.findById(pessoaId).map(pessoa -> lote.vagaIds().stream()
                .map(vagaId -> {
                    Vaga vaga = vagaRepository.findById(vagaId)
                            .orElseThrow(() -> new CampoInvalidoException("vagaIds", "não existe a vaga " + vagaId));
                    return CandidaturaRespostaDTO.fromModel(candidaturaRepository.save(new Candidatura(pessoa, vaga)));
                })
                .toList());
    }

    public boolean desistir(Long pessoaId, Long candidaturaId) {
        return candidaturaRepository.findByIdAndPessoaId(candidaturaId, pessoaId)
                .map(c -> {
                    candidaturaRepository.delete(c);
                    return true;
                })
                .orElse(false);
    }
}
```

---

## Passo 5: Controllers (`controller/`)

### 5.1. `PessoaController.java`

**Arquivo:** `src/main/java/lequedevagas/demo/controller/PessoaController.java`

```java
package lequedevagas.demo.controller;

import jakarta.validation.Valid;
import lequedevagas.demo.dto.pessoa.PessoaRequisicaoDTO;
import lequedevagas.demo.dto.pessoa.PessoaRespostaDTO;
import lequedevagas.demo.service.PessoaService;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/pessoas")
public class PessoaController {

    private final PessoaService pessoaService;

    public PessoaController(PessoaService pessoaService) {
        this.pessoaService = pessoaService;
    }

    @PostMapping
    public ResponseEntity<PessoaRespostaDTO> criar(@RequestBody @Valid PessoaRequisicaoDTO dto) {
        return ResponseEntity.status(HttpStatus.CREATED).body(pessoaService.criar(dto));
    }
}
```

### 5.2. `CandidaturaController.java`

Expõe as rotas aninhadas sob `/pessoas/{pessoaId}/candidaturas`.

**Arquivo:** `src/main/java/lequedevagas/demo/controller/CandidaturaController.java`

```java
package lequedevagas.demo.controller;

import jakarta.validation.Valid;
import lequedevagas.demo.dto.candidatura.CandidaturaRequisicaoDTO;
import lequedevagas.demo.dto.candidatura.CandidaturaRespostaDTO;
import lequedevagas.demo.dto.candidatura.LoteDeCandidaturasDTO;
import lequedevagas.demo.service.CandidaturaService;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.net.URI;
import java.util.List;

@RestController
@RequestMapping("/pessoas/{pessoaId}/candidaturas")
public class CandidaturaController {

    private final CandidaturaService candidaturaService;

    public CandidaturaController(CandidaturaService candidaturaService) {
        this.candidaturaService = candidaturaService;
    }

    @GetMapping
    public ResponseEntity<List<CandidaturaRespostaDTO>> listar(@PathVariable Long pessoaId) {
        return candidaturaService.listarDa(pessoaId)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    @PostMapping
    public ResponseEntity<CandidaturaRespostaDTO> candidatar(@PathVariable Long pessoaId,
                                                             @Valid @RequestBody CandidaturaRequisicaoDTO entrada) {
        return candidaturaService.candidatar(pessoaId, entrada)
                .map(c -> ResponseEntity
                        .created(URI.create("/pessoas/" + pessoaId + "/candidaturas/" + c.id()))
                        .body(c))
                .orElse(ResponseEntity.notFound().build());
    }

    @PostMapping("/lote")
    public ResponseEntity<List<CandidaturaRespostaDTO>> candidatarEmLote(@PathVariable Long pessoaId,
                                                                         @Valid @RequestBody LoteDeCandidaturasDTO lote) {
        return candidaturaService.candidatarEmLote(pessoaId, lote)
                .map(criadas -> ResponseEntity.status(HttpStatus.CREATED).body(criadas))
                .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{candidaturaId}")
    public ResponseEntity<Void> desistir(@PathVariable Long pessoaId, @PathVariable Long candidaturaId) {
        return candidaturaService.desistir(pessoaId, candidaturaId)
                ? ResponseEntity.noContent().build()
                : ResponseEntity.notFound().build();
    }
}
```

---

## Passo 6: Carga Inicial SQL (`src/main/resources/dados/`) e Configuração

### 6.1. `src/main/resources/dados/pessoas.sql`

```sql
INSERT INTO pessoa (nome, email, area_interesse, senioridade) VALUES
    ('Ana Nogueira', 'ana@exemplo.com', 'Front-end', 'Júnior'),
    ('Bruno Sales', 'bruno@exemplo.com', 'Back-end', 'Júnior'),
    ('Carla Menezes', 'carla@exemplo.com', 'Dados', 'Estágio'),
    ('Diego Tavares', 'diego@exemplo.com', 'Front-end', 'Pleno'),
    ('Elisa Prado', 'elisa@exemplo.com', 'Mobile', 'Júnior'),
    ('Fábio Vasconcelos', 'fabio@exemplo.com', 'Back-end', 'Pleno')
ON CONFLICT (email) DO NOTHING;
```

### 6.2. `src/main/resources/dados/candidaturas.sql`

```sql
INSERT INTO candidatura (pessoa_id, vaga_id, criada_em)
SELECT p.id, v.id, carga.criada_em
FROM (VALUES
          ('ana@exemplo.com',   'Pessoa Desenvolvedora Front-end Júnior', TIMESTAMP '2026-10-05 09:30:00'),
          ('ana@exemplo.com',   'Pessoa Desenvolvedora React Júnior',     TIMESTAMP '2026-10-06 14:10:00'),
          ('bruno@exemplo.com', 'Pessoa Desenvolvedora Java Júnior',      TIMESTAMP '2026-10-07 11:00:00'),
          ('carla@exemplo.com', 'Estágio em Dados',                       TIMESTAMP '2026-10-08 16:45:00')
     ) AS carga (email, titulo, criada_em)
         JOIN pessoa p ON p.email = carga.email
         JOIN vaga v   ON v.titulo = carga.titulo
WHERE NOT EXISTS (SELECT 1 FROM candidatura)
ORDER BY carga.criada_em;
```

### 6.3. Atualizar `src/main/resources/application.properties`

Garanta que `pessoas.sql` e `candidaturas.sql` estejam listados na ordem correta em `data-locations` (sempre **depois** de `vagas.sql`):

```properties
spring.sql.init.data-locations=classpath:dados/empresas.sql,classpath:dados/vagas.sql,classpath:dados/tecnologias.sql,classpath:dados/pessoas.sql,classpath:dados/candidaturas.sql
```

---

## Passo 7: Testes Rápidos (`.http`)

```http
### Listar candidaturas da pessoa 1
GET http://localhost:8080/pessoas/1/candidaturas

### Candidatar pessoa 1 em uma vaga
POST http://localhost:8080/pessoas/1/candidaturas
Content-Type: application/json

{
  "vagaId": 3
}

### Candidatar em lote (tudo ou nada)
POST http://localhost:8080/pessoas/2/candidaturas/lote
Content-Type: application/json

{
  "vagaIds": [1, 2]
}

### Desistir de uma candidatura
DELETE http://localhost:8080/pessoas/1/candidaturas/1
```