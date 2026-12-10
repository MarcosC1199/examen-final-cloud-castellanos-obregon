# Examen Final – Cloud Computing
## Infraestructura como Código en AWS con CloudFormation y GitHub Actions

**Universidad Francisco de Paula Santander Ocaña – Ingeniería de Sistemas**
**Integrantes:**
- Integrante 1: Marcos Castellanos – código 0192059 (stacks S3, IAM, Security y workflow deploy.yml)
- Integrante 2: Sebastián Obregón – código 0192687 (stacks EC2, ALB-ASG, Automation y workflow destroy.yml)

**Nombre de los recursos en AWS:** `Castellanos-Obregon` (ej. `SecurityGroups-Castellanos-Obregon`, `ALB-ASG-Castellanos-Obregon`)

### Arquitectura

| # | Stack (nombre en AWS) | Plantilla | Contenido |
|---|---|---|---|
| 1 | `S3-<Nombre-Apellido>` | `templates/s3.yml` | Bucket privado con `app/`, `logs/deploy/`, `logs/debug/` |
| 2 | `IAM-<Nombre-Apellido>` | `templates/iam.yml` | Política de mínimo privilegio, rol EC2 e Instance Profile |
| 3 | `SecurityGroups-<Nombre-Apellido>` | `templates/security.yml` | SG de la EC2, SG del ALB y SG de las instancias del ASG |
| 4 | `EC2-<Nombre-Apellido>` | `templates/ec2.yml` | EC2 Amazon Linux 2023 + Elastic IP + Apache + logs a S3 |
| 5 | `ALB-ASG-<Nombre-Apellido>` | `templates/alb-asg.yml` | ALB, Target Group, Launch Template v1, ASG multi-AZ y Warm Pool |
| 6 | `Automation-<Nombre-Apellido>` | `templates/automation.yml` | 4 Scheduled Actions + Launch Template v2 + Instance Refresh |

Los stacks se comunican mediante **Exports / Fn::ImportValue** (p. ej. `Wilder-Andres-S3-BucketName`).
Se usa la **VPC por defecto** de la región (Internet Gateway + una subred pública por AZ).

### Estructura

```
.github/workflows/
├── deploy.yml     # crea los 6 stacks en orden (solo desde main)
└── destroy.yml    # elimina los 6 stacks en orden inverso (manual, confirmación "DESTRUIR")
templates/
├── s3.yml  ├── iam.yml  ├── security.yml
├── ec2.yml ├── alb-asg.yml └── automation.yml
web/               # aplicación web que se empaqueta en app.zip y se sube a S3
README.md
```

### Configuración
1. En `deploy.yml` y `destroy.yml` cambiar `STUDENT: Wilder-Andres` por su `Nombre-Apellido`.
2. Settings → Environments → `production` → Deployment branches: solo `main`.
3. Secrets del environment: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (y `AWS_SESSION_TOKEN` si usa credenciales temporales).

### GitFlow
`feature/*` → PR → `develop` → PR → `main` → **deploy automático**.
`main` y `develop` protegidas: PR obligatorio, 1 aprobación, aprobaciones obsoletas descartadas y aprobación del último push.

### Destrucción
Actions → **Destroy - Infraestructura AWS** → Run workflow (rama `main`) → escribir `DESTRUIR`.
