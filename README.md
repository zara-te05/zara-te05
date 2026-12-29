<div align="center">

![Diego Zárate · Backend Developer · QA Automation · CI/CD](./assets/header.svg)

[![GitHub followers](https://img.shields.io/github/followers/zara-te05?label=Followers&style=flat-square&color=0e75b6)](https://github.com/zara-te05)
[![Profile Views](https://komarev.com/ghpvc/?username=zara-te05&label=Profile+Views&color=0e75b6&style=flat-square)](https://github.com/zara-te05)

</div>

---

## Sobre mí

```python
class DiegoZarate:
    def __init__(self):
        self.role      = "Backend Developer & QA Automation"
        self.education = "Computer Science Student"
        self.location  = "México"
        self.languages = ["C#", "Python", "SQL"]
        self.backend   = [".NET", "FastAPI"]
        self.testing   = ["Unit", "Integration", "API", "E2E", "Smoke"]
        self.delivery  = ["GitHub Actions", "Branch protection", "AWS"]
        self.next_step = "Entry-level DevOps"
        self.quote     = "Build systems that make sense — then make them better."
```

Soy desarrollador backend. Construyo APIs con **C# / .NET** y **Python / FastAPI**, las cubro con pruebas automatizadas y armo el pipeline que las lleva hasta **AWS**. Me interesa el recorrido completo de un cambio: que esté bien escrito, que esté probado y que llegue a producción sin pasos manuales. Mi siguiente paso es **DevOps**.

---

## Cómo entrego software

```mermaid
flowchart LR
    A[Pull request] --> B[Unit]
    B --> C[Integration + API]
    C --> D[E2E]
    D --> E{Checks obligatorios}
    E -- Falla --> A
    E -- Pasa --> F[Merge a main]
    F --> G[Deploy a AWS]
    G --> H[Smoke test]
```

- **Pruebas en cada pull request:** los workflows de GitHub Actions las ejecutan de forma automática.
- **Ramas protegidas:** si un check obligatorio falla, no hay merge a `main`.
- **Despliegue automático:** el merge a `main` publica en AWS y un smoke test confirma que el servicio responde.

---

## Tech Stack

| Área | Tecnologías |
|---|---|
| **Backend** | ![C#](https://img.shields.io/badge/C%23-0e75b6?style=flat-square) ![.NET](https://img.shields.io/badge/.NET-0e75b6?style=flat-square&logo=dotnet&logoColor=white) ![Python](https://img.shields.io/badge/Python-0e75b6?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-0e75b6?style=flat-square&logo=fastapi&logoColor=white) |
| **Bases de datos** | ![SQL Server](https://img.shields.io/badge/SQL%20Server-0e75b6?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-0e75b6?style=flat-square&logo=mysql&logoColor=white) |
| **Testing** | ![Pytest](https://img.shields.io/badge/Pytest-0e75b6?style=flat-square&logo=pytest&logoColor=white) |
| **CI/CD y cloud** | ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0e75b6?style=flat-square&logo=githubactions&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-0e75b6?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-0e75b6?style=flat-square&logo=docker&logoColor=white) |
| **Herramientas** | ![Git](https://img.shields.io/badge/Git-0e75b6?style=flat-square&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-0e75b6?style=flat-square&logo=linux&logoColor=white) |

### Qué pruebo

| Tipo de prueba | Qué verifica |
|---|---|
| Unit | La lógica de una función o clase, aislada |
| Integration | Que el código y la base de datos funcionen juntos |
| API | Contratos, códigos de estado, validaciones y errores |
| E2E | Flujos completos, como los vive el usuario |
| Smoke | Que lo esencial responda después de un despliegue |

---

## GitHub Stats

<div align="center">

![GitHub Stats](./assets/stats.svg)
&nbsp;
![Top Languages](./assets/langs.svg)

![GitHub Streak](./assets/streak.svg)

</div>

---

## Actualmente aprendiendo

- Pipelines de CI/CD con GitHub Actions y despliegue en AWS
- Docker y orquestación de contenedores
- Patrones avanzados de FastAPI y programación asíncrona
- Arquitectura de microservicios
- Comunicación técnica en inglés

---

## Colaboración

- Abierto a proyectos de backend, automatización de pruebas y CI/CD
- Pregúntame sobre .NET, FastAPI, SQL, testing o GitHub Actions
- Interesado en proyectos con impacto real en educación y finanzas
- Disponible para oportunidades remotas y freelance

---

## Contacto

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-0e75b6?style=flat-square&logo=github&logoColor=white)](https://github.com/zara-te05)

<!-- Pon tus datos y saca estas dos líneas del comentario:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0e75b6?style=flat-square)](https://www.linkedin.com/in/TU-USUARIO)
[![Email](https://img.shields.io/badge/Email-0e75b6?style=flat-square&logo=gmail&logoColor=white)](mailto:TU-CORREO)
-->

</div>

---

<div align="center">

**Si alguno de mis proyectos te fue útil, considera darle una estrella**

</div>
