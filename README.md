# Infraestructura como código · Examen final Cloud Computing

Infraestructura en AWS con CloudFormation, desplegada desde GitHub Actions. El proyecto web que se publica vive en el repositorio [cloud-examen-final-web-0192164-0192163](https://github.com/Andressalasf/cloud-examen-final-web-0192164-0192163).

## Integrantes

| Integrante | Código | Responsable de |
|---|---|---|
| Andrés Felipe Salas Niño (@Andressalasf) | 0192164 | Stacks S3 Storage, IAM Security y Security; workflow `deploy.yml` |
| Javier Quintero (@javierquinterocl) | 0192163 | Stacks EC2 Estática, Balanceo y Escalabilidad, y Automatización; workflow `destroy.yml` |

## Estructura

```
.github/workflows/
  deploy.yml
  destroy.yml
templates/
  s3.yml
  iam.yml
  security.yml
  ec2.yml
  alb-asg.yml
  automation.yml
README.md
```

## Flujo de trabajo

- `main`: única rama que despliega hacia AWS.
- `develop`: rama de integración.
- `feature/*`: una rama por template o workflow, integrada a `develop` con Pull Request aprobado por el otro integrante.
