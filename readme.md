# Configuración de enviroments
Se utiliza nestjs/config que ayuda a cargar valores desde un archivo .env

Para instalar la dependencia ejecutamos el siguiente comando

```bash
pnpm i @nestjs/config
```

y debemos configurarlo en app.module.ts de la siguiente manera

```typescript
@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true, // Permite que ConfigService este disponible en otros módulos
      envFilePath: '.env', // Especifica ruta del archivo .env
    }),
  ],
})
export class AppModule { }
```

# Configuracion de TypeOrm

Comando para instlación de las dependencias

```bash
pnpm i @nestjs/typeorm typeorm
```

La siguiente dependencia es el cliente de postgres para nodejs que permite conectar el proyecto con postgres

```bash
pnpm i pg
```

Creamos un archivo en src/config/database.config.ts con el siguiente contenido

```typescript
import { registerAs } from "@nestjs/config";

export default registerAs('database', () => ({
    type: process.env.DB_TYPE,
    host: process.env.DB_HOST,
    port: process.env.DB_PORT,
    username: process.env.DB_USERNAME,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_DATABASE,
    autoLoadEntities: true, // Esto evita registrar manualmente las entidades
}));
```

y el app.module.ts se coloca lo siguiente

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import databaseConfig from './config/database.config';
import { TypeOrmModule, TypeOrmModuleOptions } from '@nestjs/typeorm';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: '.env',
      load: [databaseConfig]
    }),
    TypeOrmModule.forRootAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => configService.get<TypeOrmModuleOptions>('database') as TypeOrmModuleOptions,
    })
  ],
})
export class AppModule { }

```

# Configuración de swagger

Comnado para instalar dependencia

```bash
pnpm i @nestjs/swagger
```
y para poder configurar en main.ts ponemos esto

```typescript
async function bootstrap() {
  const app = await NestFactory.create<NestExpressApplication>(AppModule);

  // Configuración de swagger 
  const config = new DocumentBuilder()
    .setTitle('Transactions API')
    .setDescription('The transactions API description')
    .setVersion('1.0')
    .build();
  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('docs', app, document);

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

# Configuraciones globales (evita que se envie información no deseada)

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }),
);
```

Para usar ValidationPipe es necesario estas dependencias

```bash
pnpm i class-validator
pnpm i class-transformer
```

# saxsa
```bash
pnpm i @nestjs/cqrs
```



# Comandos útiles
Crea un modulo

```bash
nest g module name_module
```

Crea un controlador, "--no-spec" especifica que no queremos crear un file de unittest

```bash
nest g controller name_controller --no-spec
```
