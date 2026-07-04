# Networking Route 53 — Zonas hospedadas, registros A/CNAME/Alias y resolución básica

## Objetivo

Crear una **zona hospedada privada** de Route 53 asociada a una VPC, configurar los tres tipos de registro más usados (**A**, **CNAME** y **Alias**), y entender la diferencia fundamental entre un registro Alias y un CNAME tradicional — un matiz que genera mucha confusión y que es exclusivo de Route 53 frente a otros proveedores DNS.

## Por qué empezar con zona privada y no pública

Una zona hospedada **pública** requiere ser propietario de un dominio real registrado (o delegar sus NS al menos) para que la resolución funcione desde internet — no es algo que se pueda demostrar de forma autocontenida en un laboratorio sin depender de tener un dominio a mano. Una zona hospedada **privada**, en cambio, resuelve nombres **solo dentro de una o más VPCs controladas**, así que se puede crear y verificar todo el comportamiento sin depender de infraestructura externa. Los conceptos de registros (A, CNAME, Alias) son idénticos en ambos casos — lo único que cambia es el ámbito de resolución.

## Los tres tipos de registro de esta práctica

| Tipo | Apunta a | Ejemplo de uso |
|---|---|---|
| **A** | Una dirección IP directamente | `db.interno.practica` → `10.100.1.50` |
| **CNAME** | Otro nombre DNS (que a su vez se resuelve) | `www.interno.practica` → `app.interno.practica` |
| **Alias** | Un recurso de AWS (ALB, CloudFront, S3, otro registro Route 53) | `app.interno.practica` → ALB de AWS, sin IP fija |

**La diferencia clave entre Alias y CNAME** (el corazón conceptual de esta práctica):

| | CNAME | Alias (exclusivo de Route 53) |
|---|---|---|
| Puede usarse en el nombre raíz de la zona (`interno.practica`, sin subdominio) | **No** — el estándar DNS lo prohíbe | **Sí** — Route 53 lo resuelve internamente como si fuera un A record |
| Coste de las consultas | Se cobra | Las consultas Alias hacia recursos de AWS son **gratuitas** |
| Sigue resolviendo si el recurso destino cambia de IP | Sí, pero añade un salto extra de resolución | Sí, sin salto extra — Route 53 devuelve la IP directamente |
| Tiempo de propagación tras cambio del destino | Depende del TTL del CNAME | Instantáneo, gestionado internamente por AWS |

## Arquitectura de la práctica

```
VPC
 ├── Zona Hospedada Privada: interno.practica
 │     ├── Registro A:      servidor.interno.practica    → IP fija de una instancia
 │     ├── Registro CNAME:  www.interno.practica          → servidor.interno.practica
 │     └── Registro Alias:  app.interno.practica          → Application Load Balancer
 │
 ├── Instancia (responde en el registro A)
 └── Application Load Balancer + instancia detrás (para el registro Alias)
```

## Paso 1: Plantilla CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: >
  Practica 2 - Route 53: Zona privada, registros A, CNAME y Alias.

Resources:

  Practica2Vpc:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: '10.100.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: 'Practica2-VPC'

  PublicSubnetA:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica2Vpc
      CidrBlock: '10.100.1.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true

  PublicSubnetB:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica2Vpc
      CidrBlock: '10.100.2.0/24'
      AvailabilityZone: !Select [1, !GetAZs '']
      MapPublicIpOnLaunch: true

  InternetGateway:
    Type: 'AWS::EC2::InternetGateway'

  AttachGateway:
    Type: 'AWS::EC2::VPCGatewayAttachment'
    Properties:
      VpcId: !Ref Practica2Vpc
      InternetGatewayId: !Ref InternetGateway

  PublicRouteTable:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref Practica2Vpc

  PublicRoute:
    Type: 'AWS::EC2::Route'
    DependsOn: AttachGateway
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: '0.0.0.0/0'
      GatewayId: !Ref InternetGateway

  SubnetARouteAssoc:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PublicSubnetA
      RouteTableId: !Ref PublicRouteTable

  SubnetBRouteAssoc:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PublicSubnetB
      RouteTableId: !Ref PublicRouteTable

  ## ============================================
  ## ZONA HOSPEDADA PRIVADA
  ## ============================================
  PrivateHostedZone:
    Type: 'AWS::Route53::HostedZone'
    Properties:
      Name: 'interno.practica'
      VPCs:
        - VPCId: !Ref Practica2Vpc
          VPCRegion: !Ref 'AWS::Region'
      HostedZoneConfig:
        Comment: 'Practica 2 - Zona privada para registros A, CNAME y Alias'

  ## ============================================
  ## Instancia para el registro A
  ## ============================================
  InstanceSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Permite HTTP desde la VPC'
      VpcId: !Ref Practica2Vpc
      SecurityGroupIngress:
        - IpProtocol: 'tcp'
          FromPort: 80
          ToPort: 80
          CidrIp: '10.100.0.0/16'

  InstanceRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'Practica2-Instance-Role'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: 'ec2.amazonaws.com'
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - 'arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore'

  InstanceProfile:
    Type: 'AWS::IAM::InstanceProfile'
    Properties:
      Roles:
        - !Ref InstanceRole

  ServidorInstance:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      IamInstanceProfile: !Ref InstanceProfile
      SubnetId: !Ref PublicSubnetA
      SecurityGroupIds:
        - !GetAtt InstanceSecurityGroup.GroupId
      Tags:
        - Key: Name
          Value: 'Practica2-Servidor'
      UserData:
        Fn::Base64: |
          #!/bin/bash
          dnf install -y nginx
          echo "<h1>Registro A - servidor.interno.practica</h1>" > /usr/share/nginx/html/index.html
          systemctl enable nginx
          systemctl start nginx

  ## ============================================
  ## ALB para el registro Alias
  ## ============================================
  AlbSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Permite HTTP hacia el ALB desde la VPC'
      VpcId: !Ref Practica2Vpc
      SecurityGroupIngress:
        - IpProtocol: 'tcp'
          FromPort: 80
          ToPort: 80
          CidrIp: '10.100.0.0/16'

  AppInstance:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      IamInstanceProfile: !Ref InstanceProfile
      SubnetId: !Ref PublicSubnetA
      SecurityGroupIds:
        - !GetAtt InstanceSecurityGroup.GroupId
      Tags:
        - Key: Name
          Value: 'Practica2-App-Detras-ALB'
      UserData:
        Fn::Base64: |
          #!/bin/bash
          dnf install -y nginx
          echo "<h1>Registro Alias - app.interno.practica (via ALB)</h1>" > /usr/share/nginx/html/index.html
          systemctl enable nginx
          systemctl start nginx

  ApplicationLoadBalancer:
    Type: 'AWS::ElasticLoadBalancingV2::LoadBalancer'
    Properties:
      Name: 'Practica2-ALB'
      Type: 'application'
      Scheme: 'internet-facing'
      Subnets:
        - !Ref PublicSubnetA
        - !Ref PublicSubnetB
      SecurityGroups:
        - !GetAtt AlbSecurityGroup.GroupId

  TargetGroup:
    Type: 'AWS::ElasticLoadBalancingV2::TargetGroup'
    Properties:
      Name: 'Practica2-TG'
      Port: 80
      Protocol: 'HTTP'
      VpcId: !Ref Practica2Vpc
      TargetType: 'instance'
      Targets:
        - Id: !Ref AppInstance
      HealthCheckPath: '/'
      HealthCheckIntervalSeconds: 15

  Listener:
    Type: 'AWS::ElasticLoadBalancingV2::Listener'
    Properties:
      LoadBalancerArn: !Ref ApplicationLoadBalancer
      Port: 80
      Protocol: 'HTTP'
      DefaultActions:
        - Type: 'forward'
          TargetGroupArn: !Ref TargetGroup

  ## ============================================
  ## REGISTROS DNS
  ## ============================================

  ## Registro A: apunta directamente a la IP privada de la instancia
  RegistroA:
    Type: 'AWS::Route53::RecordSet'
    Properties:
      HostedZoneId: !Ref PrivateHostedZone
      Name: 'servidor.interno.practica'
      Type: 'A'
      TTL: '300'
      ResourceRecords:
        - !GetAtt ServidorInstance.PrivateIp

  ## Registro CNAME: apunta al nombre del registro A (no a una IP)
  RegistroCname:
    Type: 'AWS::Route53::RecordSet'
    DependsOn: RegistroA
    Properties:
      HostedZoneId: !Ref PrivateHostedZone
      Name: 'www.interno.practica'
      Type: 'CNAME'
      TTL: '300'
      ResourceRecords:
        - 'servidor.interno.practica'

  ## Registro Alias: apunta directamente al ALB, sin IP ni TTL explicito
  RegistroAlias:
    Type: 'AWS::Route53::RecordSet'
    Properties:
      HostedZoneId: !Ref PrivateHostedZone
      Name: 'app.interno.practica'
      Type: 'A'
      AliasTarget:
        DNSName: !GetAtt ApplicationLoadBalancer.DNSName
        HostedZoneId: !GetAtt ApplicationLoadBalancer.CanonicalHostedZoneID
        EvaluateTargetHealth: true

Outputs:
  HostedZoneId:
    Value: !Ref PrivateHostedZone
  ServidorPrivateIp:
    Value: !GetAtt ServidorInstance.PrivateIp
  AlbDnsName:
    Value: !GetAtt ApplicationLoadBalancer.DNSName
  ServidorInstanceId:
    Value: !Ref ServidorInstance
```

**Puntos clave de la plantilla:**

- **`VPCs` en `HostedZoneConfig`** — esto es lo que convierte la zona en **privada**; sin este bloque, Route 53 crearía una zona pública que necesitaría delegación de NS externa para funcionar.
- **El registro Alias usa `Type: 'A'`, no un tipo "Alias" separado** — esto sorprende a quien lo ve por primera vez: en Route 53, un Alias **no es un tipo de registro distinto**, es un registro A (o AAAA) normal que, en vez de `ResourceRecords` con una IP, usa el bloque `AliasTarget` apuntando a un recurso de AWS. Es la razón técnica de por qué un Alias sí puede coexistir con otros registros en el nombre raíz de la zona — para DNS, sigue pareciendo un A record estándar.
- **`EvaluateTargetHealth: true`** — activa la propiedad más potente de los Alias hacia recursos de AWS: Route 53 puede comprobar si el ALB tiene targets sanos y, si no los tiene, dejar de resolver hacia él (útil en configuraciones de failover).
- **`CanonicalHostedZoneID`** del ALB — cada tipo de recurso de AWS (ALB, S3, CloudFront) tiene su propio "Hosted Zone ID" canónico predefinido por AWS que identifica el servicio; no es una zona gestionada manualmente, es un identificador fijo que Route 53 usa internamente para saber cómo resolver el Alias.

## Paso 2: Desplegar

```bash
aws cloudformation deploy --template-file practica2-route53.yaml --stack-name Practica2-DNS --capabilities CAPABILITY_NAMED_IAM --region eu-west-1
```

## Paso 3: Conéctate a una instancia dentro de la VPC para probar la resolución

La zona es **privada**, así que solo se puede resolver desde dentro de la VPC asociada — una terminal local nunca podrá resolver `interno.practica`, y eso es exactamente el comportamiento esperado.

```bash
INSTANCE_ID=$(aws cloudformation describe-stacks --stack-name Practica2-DNS --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='ServidorInstanceId'].OutputValue" --output text)

aws ssm start-session --target $INSTANCE_ID --region eu-west-1
```

## Paso 4: Prueba el registro A

```bash
nslookup servidor.interno.practica
```

Debería resolver directamente a la IP privada de la instancia (`10.100.1.x`).

## Paso 5: Prueba el registro CNAME — observa el salto adicional

```bash
nslookup www.interno.practica
```

En la salida se ve el encadenamiento: primero resuelve `www.interno.practica` hacia `servidor.interno.practica`, y **después** resuelve ese nombre hacia la IP — dos pasos de resolución encadenados, visibles en la salida del comando.

## Paso 6: Prueba el registro Alias

```bash
nslookup app.interno.practica
```

A diferencia del CNAME, aquí Route 53 devuelve **directamente una IP** (una de las IPs del ALB) — sin mostrar ningún nombre intermedio, aunque conceptualmente "apunta" al ALB de la misma manera que el CNAME apuntaba al registro A. Este es el comportamiento que hace que los Alias sean indistinguibles de un A record normal desde el punto de vista del cliente DNS.

## Paso 7: Verifica el contenido real vía HTTP

```bash
curl http://servidor.interno.practica
curl http://www.interno.practica
curl http://app.interno.practica
```

Deberían verse tres respuestas HTML distintas, confirmando que cada registro resuelve hacia el recurso correcto y sirve contenido real.

## Paso 8: El ejercicio conceptual — intenta crear un CNAME en el nombre raíz (fallará)

Sal de la sesión (`exit`) y, desde la terminal local, intenta crear un CNAME apuntando desde el propio nombre raíz de la zona (`interno.practica`, sin subdominio):

```bash
HOSTED_ZONE_ID=$(aws cloudformation describe-stacks --stack-name Practica2-DNS --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='HostedZoneId'].OutputValue" --output text)

cat <<'EOF' > /tmp/cname-raiz.json
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "interno.practica",
      "Type": "CNAME",
      "TTL": 300,
      "ResourceRecords": [{"Value": "servidor.interno.practica"}]
    }
  }]
}
EOF

aws route53 change-resource-record-sets --hosted-zone-id $HOSTED_ZONE_ID --change-batch file:///tmp/cname-raiz.json --region eu-west-1
```

Esto debería fallar con un error indicando que ya existe un registro `SOA`/`NS` en ese nombre (Route 53 crea automáticamente registros SOA y NS en la raíz de toda zona, y el estándar DNS no permite que un CNAME coexista con otros tipos de registro en el mismo nombre). **Este es exactamente el problema que un Alias resuelve** — si se intentara con `Type: A` + `AliasTarget` en vez de `CNAME`, sí funcionaría, porque técnicamente sigue siendo un registro A.

## Paso 9: Limpieza

```bash
aws cloudformation delete-stack --stack-name Practica2-DNS --region eu-west-1
aws cloudformation describe-stacks --stack-name Practica2-DNS --region eu-west-1
```