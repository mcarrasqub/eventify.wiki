<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Reglas de programación del Backend</h1>
<p>Reglas <strong>obligatorias</strong> para todo el código de backend que se cree, modifique o refactorice. <strong>Stack:</strong> NestJS + TypeScript + TypeORM.</p>
<p>El <em>formato</em> del código (linter/formateador) se define en la Guía de estilo; este documento define el <em>fondo</em>: qué hace cada parte del código y dónde vive.</p>
<blockquote>
<p>Ningún commit se realiza sin pasar antes por el formateador y el linter. Un commit con errores de formato o de lint se considera incompleto.</p>
</blockquote>
<hr>
<h2>1. Principios generales y tipado</h2>
<ul>
<li><strong>Responsabilidad única:</strong> cada módulo, Controller, Service, Entity, DTO, Guard o helper contiene solo la lógica que le corresponde.</li>
<li><strong>Reutilización:</strong> no duplicar lógica; lo compartido va en un Service, Guard, helper o función reutilizable.</li>
<li><strong>Consistencia:</strong> mismos nombres, estructura y organización en archivos similares.</li>
<li><strong>Imports:</strong> ordenados y sin los que no se usen. Los que solo se usan como tipo van con <code>import type</code>.</li>
<li><strong>Tipado:</strong> las funciones y métodos de la lógica de la aplicación definen el tipo de sus parámetros y de su retorno. Siempre se tipan los elementos del dominio (entidades, DTOs, interfaces, contratos de API).</li>
<li>Evitar <code>any</code> cuando se pueda definir el tipo correcto, porque desactiva el chequeo justo donde más se necesita. Solo se usa con razón justificada.</li>
<li>No hace falta tipar variables locales obvias que TypeScript infiere (<code>const age = 25;</code>).</li>
</ul>
<pre><code class="language-ts">// Evitar
show(req: any, res: any) { ... }

// Preferir
calculateTotal(price: number, tax: number): number { return price + tax; }
</code></pre>
<hr>
<h2>2. Módulos</h2>
<ul>
<li>Cada funcionalidad principal tiene su propio módulo (<code>users</code>, <code>restaurants</code>, <code>reservations</code>, <code>reviews</code>), que agrupa lo altamente relacionado.</li>
<li><code>@Module()</code> describe: <code>controllers</code>, <code>providers</code> (services, repositorios, helpers), <code>imports</code> y <code>exports</code>.</li>
<li><code>AppModule</code> <strong>solo</strong> conecta y configura los módulos. Sin lógica de negocio.</li>
</ul>
<pre><code class="language-text">restaurants/
├── restaurant.module.ts
├── restaurant.controller.ts
├── restaurant.service.ts
├── restaurant.entity.ts
└── dto/
    ├── create-restaurant.dto.ts
    └── update-restaurant.dto.ts
</code></pre>
<hr>
<h2>3. Arquitectura en capas</h2>
<pre><code class="language-text">HTTP Request → Controller → Service → Repository → Base de datos
</code></pre>
<ul>
<li><strong>Controller:</strong> recibe la petición, lee parámetros/query/body, llama al Service y devuelve la respuesta. <strong>No</strong> accede a la BD ni a repositorios y <strong>no</strong> tiene lógica de negocio.</li>
<li><strong>Service:</strong> lógica de negocio y operaciones de BD. <strong>Solo los Services</strong> acceden a los repositorios de TypeORM.</li>
<li><strong>Repository:</strong> se comunica con la BD vía TypeORM, siempre desde un Service.</li>
<li>Los providers se <strong>inyectan</strong> por constructor. Todo Service lleva <code>@Injectable()</code> y se registra en <code>providers</code> del módulo.</li>
<li>TypeORM usa Data Mapper: siempre <strong>entidad + service/repositorio</strong>.</li>
</ul>
<pre><code class="language-ts">// Controller
constructor(private readonly booksService: BooksService) {}

// Service
constructor(@InjectRepository(Book) private readonly booksRepository: Repository&lt;Book&gt;) {
  super(BooksService.name);
}
</code></pre>
<p>Ejemplo de Controller completo (solo recibe, delega y devuelve):</p>
<pre><code class="language-ts">@Controller('books')
export class BooksController {
  constructor(private readonly booksService: BooksService) {}

  @Get()
  async findAll(): Promise&lt;Book[]&gt; {
    return await this.booksService.findAll();
  }

  @Get(':id')
  async findOne(@Param('id') id: string): Promise&lt;Book&gt; {
    return await this.booksService.findOne(Number(id));
  }

  @Post()
  async create(@Body() createBookDto: CreateBookDto): Promise&lt;Book&gt; {
    return await this.booksService.create(createBookDto);
  }
}
</code></pre>
<hr>
<h2>4. Rutas y métodos HTTP</h2>
<p>Las rutas representan <strong>recursos, no acciones</strong> (nunca <code>/getRestaurants</code>). Recurso en plural (<code>@Controller('books')</code>) y prefijo global <code>api</code> en <code>main.ts</code>.</p>

Método | Ruta | Propósito
-- | -- | --
GET | /api/restaurants | Listar
GET | /api/restaurants/:id | Obtener uno
POST | /api/restaurants | Crear
PATCH | /api/restaurants/:id | Actualizar parcialmente
PUT | /api/restaurants/:id | Reemplazar completo
DELETE | /api/restaurants/:id | Eliminar


<p>El <code>:id</code> llega como <code>string</code>: convertirlo con <code>Number(id)</code> antes de pasarlo al Service.</p>
<hr>
<h2>5. Entidades y relaciones</h2>
<p>Una entidad representa una tabla y <strong>solo</strong> contiene columnas, llaves primarias/foráneas y relaciones.</p>
<ul>
<li>Decoradores base: <code>@Entity()</code>, <code>@PrimaryGeneratedColumn()</code>, <code>@Column()</code>, <code>@CreateDateColumn()</code>.</li>
<li>Columnas opcionales: <code>nullable: true</code> y tipo <code>string | null</code>.</li>
<li>Relaciones: <code>OneToMany</code>, <code>ManyToOne</code>, <code>OneToOne</code>. <strong>Siempre con <code>Relation&lt;T&gt;</code></strong> para evitar referencias circulares.</li>
<li>En <code>ManyToOne</code>: <code>@JoinColumn</code> y, si aplica, <code>onDelete: 'CASCADE'</code>.</li>
</ul>
<pre><code class="language-ts">@Entity()
export class Review {
  @PrimaryGeneratedColumn()
  id: number;

  @ManyToOne(() =&gt; Book, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'bookId' })
  book: Relation&lt;Book&gt;;
}
</code></pre>
<hr>
<h2>6. DTOs e interfaces</h2>
<ul>
<li>Todo dato del frontend entra por un <strong>DTO</strong>, ubicado en <code>dto/</code> dentro de su módulo: <code>POST → CreateXDto</code>, <code>PATCH → UpdateXDto</code>.</li>
<li><strong>Nunca</strong> se usa una entidad (ni la interfaz completa) como DTO. El DTO de creación no incluye el <code>id</code>, porque todavía no existe.</li>
<li>Un DTO no se reescribe a mano copiando la entidad o interfaz: se <strong>deriva</strong> con <code>Omit</code>/<code>Pick</code> (o <code>OmitType</code>/<code>PartialType</code> de <code>@nestjs/mapped-types</code> si es clase), para que se mantenga sincronizado si el modelo cambia.</li>
<li><code>interface</code> para objetos y contratos de dominio; <code>type</code> para uniones, literales e intersecciones.</li>
<li>El Controller recibe el DTO con <code>@Body()</code> y lo pasa al Service, que hace <code>repository.create(dto)</code> y luego <code>save</code>.</li>
</ul>
<pre><code class="language-ts">import type { BookInterface } from './interfaces/book.interface';

export type CreateBookDto = Omit&lt;BookInterface, 'id'&gt;;
</code></pre>
<hr>
<h2>7. Asincronía</h2>
<ul>
<li>Toda operación con la BD es asíncrona: <code>async</code> / <code>await</code>.</li>
<li><code>async</code> hace que la función devuelva una promesa; <code>await</code> espera su resultado.</li>
<li>Tipar con <code>Promise&lt;T&gt;</code> (<code>Promise&lt;Book[]&gt;</code>, <code>Promise&lt;Book | null&gt;</code>). Métodos como <code>findOneBy</code> pueden devolver <code>null</code>: validar siempre ese caso.</li>
</ul>
<hr>
<h2>8. Manejo de errores y <code>BaseService</code></h2>
<p>Usar la excepción HTTP de Nest que represente el error: <code>NotFoundException</code>, <code>BadRequestException</code>, <code>UnauthorizedException</code>.</p>
<pre><code class="language-ts">if (!book) throw new NotFoundException('Book not found');
</code></pre>
<p><strong>Regla propia del equipo (no viene de las diapositivas):</strong> todos los Services extienden de <code>BaseService</code> y cada método ejecuta su lógica dentro de <code>this.execute(...)</code>, que contiene el único <code>try/catch</code>. No se escriben <code>try/catch</code> manuales en los Services.</p>
<pre><code class="language-ts">// src/common/base.service.ts
export abstract class BaseService {
  protected readonly logger: Logger;

  constructor(serviceName: string) {
    this.logger = new Logger(serviceName);
  }

  protected async execute&lt;T&gt;(operation: () =&gt; Promise&lt;T&gt;, errorMessage = 'Unexpected error'): Promise&lt;T&gt; {
    try {
      return await operation();
    } catch (error) {
      if (error instanceof HttpException) throw error; // se relanza tal cual
      this.logger.error(errorMessage, error instanceof Error ? error.stack : String(error));
      throw new InternalServerErrorException(errorMessage);
    }
  }
}

// Uso
async findOne(id: number): Promise&lt;Book&gt; {
  return this.execute(async () =&gt; {
    const book = await this.booksRepository.findOneBy({ id });
    if (!book) throw new NotFoundException('Book not found');
    return book;
  });
}

async create(createBookDto: CreateBookDto): Promise&lt;Book&gt; {
  return this.execute(async () =&gt; {
    const book = this.booksRepository.create(createBookDto);
    return await this.booksRepository.save(book);
  });
}

async remove(id: number): Promise&lt;void&gt; {
  return this.execute(async () =&gt; {
    const result = await this.booksRepository.delete(id);
    if (result.affected === 0) throw new NotFoundException('Book not found');
  });
}
</code></pre>
<p>Las <code>HttpException</code> se relanzan sin cambios (así un 404 no se vuelve 500); lo inesperado se registra y devuelve <code>InternalServerErrorException</code>.</p>
<hr>
<h2>9. Estados y enums</h2>
<p>Los estados repetidos se definen una sola vez con <code>enum</code> o <code>type</code> compartido, no escritos a mano en varios archivos.</p>
<pre><code class="language-ts">export enum ReservationStatus {
  PENDING = 'pending',
  CONFIRMED = 'confirmed',
  COMPLETED = 'completed',
  CANCELLED = 'cancelled',
}
</code></pre>
<hr>
<h2>10. Autenticación y autorización</h2>
<p>Se manejan con <strong>Guards y decorators</strong> (<code>AuthGuard</code>, <code>RoleGuard</code>, <code>Decorators</code>). Los Controllers no repiten validaciones de usuario o rol. De este modo, la lógica de control de acceso se mantiene separada de las responsabilidades del controlador.</p>
<hr>
<h2>11. Variables de entorno y <code>.env</code></h2>
<p>Todo valor sensible o dependiente del entorno va en variables de entorno (archivo <code>.env</code>), nunca escrito en el código. <strong>La URL de la API siempre va en un <code>.env</code>.</strong></p>
<pre><code class="language-env"># backend/.env
PORT=3000
CORS_ORIGIN=http://localhost:5173
SQLITE_PATH=./database.sqlite
JWT_SECRET=...

# frontend/.env  (Vite exige el prefijo VITE_)
VITE_API_BASE_URL=http://localhost:3000
</code></pre>
<ul>
<li>El frontend la usa así: <code>axios.create({ baseURL: </code>${import.meta.env.VITE_API_BASE_URL}/api<code> })</code>.</li>
<li>El <code>.env</code> va en <code>.gitignore</code>; se mantiene un <code>.env.example</code> sin valores reales.</li>
<li>Prohibido escribir URLs, puertos o secretos directamente en el código.</li>
</ul>
<hr>
<h2>12. CORS</h2>
<p>Se configura <strong>globalmente en <code>main.ts</code></strong>, con los orígenes permitidos tomados del <code>.env</code> (<code>CORS_ORIGIN</code>, separados por coma):</p>
<pre><code class="language-ts">app.enableCors({ origin: process.env.CORS_ORIGIN?.split(',') });
app.setGlobalPrefix('api');
await app.listen(process.env.PORT ?? 3000);
</code></pre>
<hr>
<h2>13. Migraciones</h2>
<p>Todo cambio en la estructura de la BD (crear tabla, agregar/quitar columna, cambiar relación, agregar restricción) se hace con <strong>migraciones</strong>, que permanecen en el historial del proyecto para rastrear y reproducir los cambios. Activar el historial de migraciones.</p>
<hr>
<h2>14. Flujo completo</h2>
<pre><code class="language-text">Vue → Servicio frontend → Axios → API REST → Controller → Service (BaseService) → Repositorio TypeORM → BD
</code></pre>
<p>Cada capa cumple solo su responsabilidad. En el frontend, Axios se llama desde los Services (no desde los componentes) y las vistas los invocan en <code>onMounted</code>.</p>
<hr>
<h2>15. Organización interna del código</h2>
<p>Dentro de un archivo se separan las partes con comentarios de título (<code>// Imports</code>, <code>// Constructor</code>, <code>// Métodos</code>), solo las que existan. No se comenta cada línea: eso es ruido, no organización.</p>
<hr>
<h2>16. Despliegue</h2>
<ul>
<li><strong>Una VM</strong> en Google Cloud con <strong>dos contenedores</strong>: <code>frontend</code> y <code>backend</code>.</li>
<li><strong>Firewall:</strong> permitir HTTP/HTTPS y abrir los puertos <code>3000</code> (backend) y <code>80</code> (frontend).</li>
<li><strong>Docker Compose</strong> en un solo <code>docker-compose.yml</code>: el backend publica <code>3000:3000</code> con <code>PORT</code>, <code>SQLITE_PATH</code> y <code>CORS_ORIGIN</code>; el frontend publica <code>80:80</code>, recibe <code>VITE_API_BASE_URL</code> y <code>depends_on: backend</code>. Un volumen (<code>backend-data:/data</code>) guarda la base SQLite para que no se pierda.</li>
<li><strong>Dockerfile del backend en multi-stage:</strong> la etapa <code>builder</code> instala todo y compila (<code>npm run build</code>); la imagen final instala solo producción (<code>npm ci --omit=dev</code>) y copia <code>dist</code> con <code>COPY --from=builder</code>. Por eso hay dos <code>npm install</code>.</li>
<li><strong>Dockerfile del frontend en multi-stage:</strong> <code>builder</code> (Node) hace un solo <code>npm install</code> y <code>npm run build</code>; la imagen final es <code>nginx:alpine</code> y solo copia <code>dist</code>, sin <code>node_modules</code>. Imagen final muy pequeña.</li>
<li>Los valores por entorno (<code>CORS_ORIGIN</code>, <code>VITE_API_BASE_URL</code>) entran por <code>ARG</code>/<code>ENV</code>/Compose, no fijos en el código.</li>
<li><strong><code>deploy.sh</code></strong> exporta <code>VITE_API_BASE_URL</code> y <code>CORS_ORIGIN</code> con la IP pública de la VM y ejecuta <code>docker compose up -d --build</code>.</li>
</ul>
<hr>
<h2>Checklist antes de hacer commit</h2>
<ul>
<li>[ ] Pasó formateador y linter.</li>
<li>[ ] Sin <code>any</code> injustificado ni imports sin usar.</li>
<li>[ ] Rutas como recursos en plural, con el método HTTP correcto.</li>
<li>[ ] Controller sin lógica ni repositorios.</li>
<li>[ ] Service extiende <code>BaseService</code> y todos sus métodos usan <code>execute</code>.</li>
<li>[ ] Datos del frontend por DTOs; relaciones con <code>Relation&lt;T&gt;</code>; estados en <code>enum</code>.</li>
<li>[ ] Auth con Guards; CORS en <code>main.ts</code>; migración por cada cambio de BD.</li>
<li>[ ] URL de la API, puerto y secretos en <code>.env</code> (y <code>.env</code> en <code>.gitignore</code>).</li>
</ul></body></html><!--EndFragment-->
</body>
</html>