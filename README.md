<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Inventario FAMEDIC - Bodega Principal</title>

    <!-- CSS embebido: estilos básicos para que todo funcione en un solo archivo -->
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: #f4f4f9;
        }

        header {
            background: #ffffff;
            border-bottom: 1px solid #ddd;
            padding: 10px 20px;
            display: flex;
            align-items: center;
        }

            header img {
                height: 60px;
            }

            header h1 {
                margin-left: 15px;
                font-size: 20px;
            }

        .container {
            padding: 20px;
        }

        h2 {
            margin-top: 25px;
            margin-bottom: 10px;
        }

        .panel {
            background: #ffffff;
            border-radius: 8px;
            padding: 15px;
            margin-bottom: 20px;
            box-shadow: 0 0 5px rgba(0,0,0,0.05);
        }

        label {
            display: block;
            margin-top: 8px;
            font-size: 14px;
        }

        input, select, textarea {
            width: 100%;
            padding: 6px;
            margin-top: 3px;
            box-sizing: border-box;
            border-radius: 4px;
            border: 1px solid #ccc;
            font-size: 14px;
        }

        textarea {
            resize: vertical;
        }

        button {
            margin-top: 10px;
            padding: 8px 14px;
            border: none;
            border-radius: 4px;
            background: #007bff;
            color: #fff;
            cursor: pointer;
            font-size: 14px;
        }

            button.secondary {
                background: #6c757d;
            }

            button.danger {
                background: #dc3545;
            }

            button.success {
                background: #28a745;
            }

            button:hover {
                opacity: 0.9;
            }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
            font-size: 13px;
        }

        th, td {
            border: 1px solid #ddd;
            padding: 6px;
            text-align: left;
        }

        th {
            background: #007bff;
            color: #fff;
        }

        .flex-row {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
        }

        .flex-col {
            flex: 1 1 280px;
        }

        .badge {
            display: inline-block;
            padding: 2px 6px;
            border-radius: 4px;
            font-size: 11px;
            color: #fff;
        }

        .badge-entrada {
            background: #28a745;
        }

        .badge-salida {
            background: #dc3545;
        }

        .text-right {
            text-align: right;
        }

        .remision {
            border: 1px solid #ccc;
            padding: 10px;
            margin-top: 10px;
            background: #fff;
        }

        .remision-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .remision-logo {
            height: 50px;
        }

        .small {
            font-size: 12px;
            color: #666;
        }

        @media print {
            /* Para impresión, escondemos controles que no se necesitan */
            .no-print {
                display: none !important;
            }

            body {
                background: #fff;
            }
        }
    </style>
</head>
<body>

    <!-- ENCABEZADO CON LOGO FAMEDIC -->
    <header class="no-print">
        <!-- Cambia el nombre del archivo por el logo real de FAMEDIC -->
        <img src="LOGO_FAMEDIC.png" alt="FAMEDIC">
        <h1>Sistema de Inventario - FAMEDIC (Bodega Principal)</h1>
    </header>

    <div class="container">

        <!-- PANEL: GESTIÓN DE PRODUCTOS (INVENTARIO) -->
        <div class="panel">
            <h2>Inventario de productos</h2>
            <div class="flex-row">
                <div class="flex-col">
                    <label>Código</label>
                    <input id="prodCodigo" type="text" placeholder="Ej: MED-001">
                    <label>Nombre</label>
                    <input id="prodNombre" type="text" placeholder="Nombre del insumo">
                </div>
                <div class="flex-col">
                    <label>Stock inicial</label>
                    <input id="prodStock" type="number" min="0" value="0">
                    <label>Unidad</label>
                    <input id="prodUnidad" type="text" placeholder="Unidades, cajas, frascos...">
                </div>
            </div>
            <button class="success no-print" onclick="agregarProducto()">Agregar / Actualizar producto</button>

            <h3 style="margin-top:20px;">Listado de inventario (bodega principal)</h3>
            <table id="tablaProductos">
                <thead>
                    <tr>
                        <th>Código</th>
                        <th>Nombre</th>
                        <th>Stock</th>
                        <th>Unidad</th>
                        <th>Última actualización</th>
                    </tr>
                </thead>
                <tbody>
                    <!-- Se llena dinámicamente con JavaScript -->
                </tbody>
            </table>
        </div>

        <!-- PANEL: ENTRADAS Y SALIDAS -->
        <div class="panel">
            <h2>Registrar entrada / salida</h2>
            <div class="flex-row">
                <div class="flex-col">
                    <label>Producto (código)</label>
                    <input id="movCodigo" type="text" placeholder="Código exacto del producto">
                    <label>Tipo de movimiento</label>
                    <select id="movTipo">
                        <option value="Entrada">Entrada</option>
                        <option value="Salida">Salida</option>
                    </select>
                </div>
                <div class="flex-col">
                    <label>Cantidad</label>
                    <input id="movCantidad" type="number" min="1" value="1">
                    <label>Usuario</label>
                    <input id="movUsuario" type="text" placeholder="Nombre del responsable">
                </div>
            </div>
            <div class="flex-row">
                <div class="flex-col">
                    <label>Número de remisión</label>
                    <input id="movRemision" type="text" placeholder="No. de remisión o soporte">
                </div>
                <div class="flex-col">
                    <label>Observaciones</label>
                    <input id="movObs" type="text" placeholder="Opcional">
                </div>
            </div>
            <button class="no-print" onclick="registrarMovimiento()">Guardar movimiento y generar remisión</button>

            <h3 style="margin-top:20px;">Movimientos recientes</h3>
            <table id="tablaMovimientos">
                <thead>
                    <tr>
                        <th>Fecha/hora</th>
                        <th>Tipo</th>
                        <th>Código</th>
                        <th>Nombre</th>
                        <th>Cantidad</th>
                        <th>Usuario</th>
                        <th>No. remisión</th>
                    </tr>
                </thead>
                <tbody>
                    <!-- Se llena dinámicamente con JavaScript -->
                </tbody>
            </table>
        </div>

        <!-- PANEL: REMISIÓN IMPRIMIBLE -->
        <div class="panel">
            <h2>Remisión generada</h2>
            <div id="remisionArea" class="remision">
                <!-- Se rellena con la última remisión -->
                <p class="small">No hay remisión generada todavía.</p>
            </div>
            <button class="secondary no-print" onclick="window.print()">Imprimir remisión actual</button>
        </div>

        <!-- PANEL: CARGA MASIVA DESDE EXCEL (PEGAR DATOS) -->
        <div class="panel no-print">
            <h2>Carga masiva desde Excel (simple)</h2>
            <p class="small">
                Exporta o copia desde Excel las columnas en este orden: Código, Nombre, Stock, Unidad.
                Pega las filas aquí, una por línea, separadas por TAB o punto y coma.
            </p>
            <textarea id="excelArea" rows="6" placeholder="Ejemplo:
MED-001\tGuantes de examen\t100\tCajas
MED-002\tJeringas 5ml\t200\tUnidades"></textarea>
            <button class="success" onclick="cargaMasiva()">Procesar carga masiva</button>
        </div>

        <!-- PANEL: REPORTE RÁPIDO DE STOCK -->
        <div class="panel">
            <h2>Reporte de stock en bodega principal</h2>
            <p class="small">Resumen por producto. Puedes imprimir esta página para tener un reporte físico.</p>
            <table id="tablaReporte">
                <thead>
                    <tr>
                        <th>Código</th>
                        <th>Nombre</th>
                        <th>Stock</th>
                        <th>Unidad</th>
                    </tr>
                </thead>
                <tbody>
                    <!-- Mismo contenido que tablaProductos, se sincroniza en JS -->
                </tbody>
            </table>
        </div>
    </div>

    <!-- JAVASCRIPT embebido: lógica de inventario en memoria -->
    <script>
        // Estructuras en memoria: listas de productos y movimientos.
        // Esto NO usa base de datos; se pierde al cerrar el navegador, pero sirve como demo local.

        const productos = [];     // {codigo, nombre, stock, unidad, fecha}
        const movimientos = [];   // histórico simple

        // Función auxiliar: fecha/hora legible
        function ahoraTexto() {
            const f = new Date();
            const pad = n => n.toString().padStart(2, '0');
            return pad(f.getDate()) + '/' + pad(f.getMonth() + 1) + '/' + f.getFullYear() +
                ' ' + pad(f.getHours()) + ':' + pad(f.getMinutes());
        }

        // Agregar o actualizar un producto en el inventario
        function agregarProducto() {
            const codigo = document.getElementById('prodCodigo').value.trim();
            const nombre = document.getElementById('prodNombre').value.trim();
            const stock = parseInt(document.getElementById('prodStock').value || '0', 10);
            const unidad = document.getElementById('prodUnidad').value.trim();

            if (!codigo || !nombre) {
                alert('Código y nombre son obligatorios.');
                return;
            }
            if (isNaN(stock) || stock < 0) {
                alert('El stock debe ser un número mayor o igual a 0.');
                return;
            }

            // Busca si ya existe el producto por código
            let prod = productos.find(p => p.codigo === codigo);
            if (!prod) {
                // Nuevo producto
                prod = { codigo, nombre, stock, unidad, fecha: ahoraTexto() };
                productos.push(prod);
            } else {
                // Actualizar datos existentes
                prod.nombre = nombre;
                prod.stock = stock;
                prod.unidad = unidad;
                prod.fecha = ahoraTexto();
            }

            limpiarFormularioProducto();
            refrescarTablas();
        }

        function limpiarFormularioProducto() {
            document.getElementById('prodCodigo').value = '';
            document.getElementById('prodNombre').value = '';
            document.getElementById('prodStock').value = '0';
            document.getElementById('prodUnidad').value = '';
        }

        // Registrar entrada o salida y generar remisión
        function registrarMovimiento() {
            const codigo = document.getElementById('movCodigo').value.trim();
            const tipo = document.getElementById('movTipo').value;
            const cantidad = parseInt(document.getElementById('movCantidad').value || '0', 10);
            const usuario = document.getElementById('movUsuario').value.trim();
            const remision = document.getElementById('movRemision').value.trim();
            const obs = document.getElementById('movObs').value.trim();

            if (!codigo || isNaN(cantidad) || cantidad <= 0) {
                alert('Debe indicar código de producto y una cantidad mayor a 0.');
                return;
            }

            const prod = productos.find(p => p.codigo === codigo);
            if (!prod) {
                alert('No existe un producto con ese código en el inventario.');
                return;
            }

            if (tipo === 'Salida' && prod.stock < cantidad) {
                if (!confirm('La salida es mayor al stock actual. ¿Desea continuar y dejar el stock en 0?')) {
                    return;
                }
            }

            // Ajuste de stock según tipo
            if (tipo === 'Entrada') {
                prod.stock += cantidad;
            } else if (tipo === 'Salida') {
                prod.stock -= cantidad;
                if (prod.stock < 0) prod.stock = 0;
            }
            prod.fecha = ahoraTexto();

            // Registrar movimiento en histórico
            const mov = {
                fecha: ahoraTexto(),
                tipo,
                codigo,
                nombre: prod.nombre,
                cantidad,
                usuario,
                remision,
                obs
            };
            movimientos.unshift(mov); // se agrega al inicio

            // Limpiar formulario de movimiento
            document.getElementById('movCodigo').value = '';
            document.getElementById('movCantidad').value = '1';
            // No se limpian usuario y remisión para repetir registros rápido

            // Actualizar tablas y remisión
            refrescarTablas();
            mostrarRemision(mov);
        }

        function refrescarTablas() {
            // Tabla de productos
            const cuerpoProd = document.querySelector('#tablaProductos tbody');
            cuerpoProd.innerHTML = '';
            productos.forEach(p => {
                const tr = document.createElement('tr');
                tr.innerHTML =
                    '<td>' + p.codigo + '</td>' +
                    '<td>' + p.nombre + '</td>' +
                    '<td>' + p.stock + '</td>' +
                    '<td>' + (p.unidad || '') + '</td>' +
                    '<td>' + (p.fecha || '') + '</td>';
                cuerpoProd.appendChild(tr);
            });

            // Tabla de movimientos (solo últimos 50 para no crecer infinito)
            const cuerpoMov = document.querySelector('#tablaMovimientos tbody');
            cuerpoMov.innerHTML = '';
            movimientos.slice(0, 50).forEach(m => {
                const tr = document.createElement('tr');
                const badgeClass = m.tipo === 'Entrada' ? 'badge badge-entrada' : 'badge badge-salida';
                tr.innerHTML =
                    '<td>' + m.fecha + '</td>' +
                    '<td><span class="' + badgeClass + '">' + m.tipo + '</span></td>' +
                    '<td>' + m.codigo + '</td>' +
                    '<td>' + m.nombre + '</td>' +
                    '<td>' + m.cantidad + '</td>' +
                    '<td>' + (m.usuario || '') + '</td>' +
                    '<td>' + (m.remision || '') + '</td>';
                cuerpoMov.appendChild(tr);
            });

            // Tabla de reporte de stock (mismo contenido que productos)
            const cuerpoRep = document.querySelector('#tablaReporte tbody');
            cuerpoRep.innerHTML = '';
            productos.forEach(p => {
                const tr = document.createElement('tr');
                tr.innerHTML =
                    '<td>' + p.codigo + '</td>' +
                    '<td>' + p.nombre + '</td>' +
                    '<td>' + p.stock + '</td>' +
                    '<td>' + (p.unidad || '') + '</td>';
                cuerpoRep.appendChild(tr);
            });
        }

        function mostrarRemision(m) {
            const area = document.getElementById('remisionArea');
            area.innerHTML = '';

            const div = document.createElement('div');
            div.innerHTML =
                '<div class="remision-header">' +
                '<div>' +
                '<h3>Remisión de ' + m.tipo + '</h3>' +
                '<p><strong>Fecha:</strong> ' + m.fecha + '</p>' +
                '<p><strong>No. remisión:</strong> ' + (m.remision || '(sin número)') + '</p>' +
                '</div>' +
                '<div>' +
                '<img class="remision-logo" src="LOGO_FAMEDIC.png" alt="FAMEDIC">' +
                '</div>' +
                '</div>' +
                '<hr>' +
                '<p><strong>Producto:</strong> ' + m.nombre + ' (' + m.codigo + ')</p>' +
                '<p><strong>Cantidad:</strong> ' + m.cantidad + '</p>' +
                '<p><strong>Usuario:</strong> ' + (m.usuario || '(no especificado)') + '</p>' +
                '<p><strong>Observaciones:</strong> ' + (m.obs || '') + '</p>';
            area.appendChild(div);
        }

        // Carga masiva pegando desde Excel
        function cargaMasiva() {
            const texto = document.getElementById('excelArea').value.trim();
            if (!texto) {
                alert('No hay datos para procesar.');
                return;
            }
            const filas = texto.split('\n');
            let procesados = 0;

            filas.forEach(linea => {
                const limpia = linea.trim();
                if (!limpia) return;

                // Separar por TAB o por punto y coma
                let partes = limpia.split('\t');
                if (partes.length < 2) {
                    partes = limpia.split(';');
                }
                if (partes.length < 2) return;

                const codigo = (partes[0] || '').trim();
                const nombre = (partes[1] || '').trim();
                const stock = parseInt((partes[2] || '0').trim() || '0', 10);
                const unidad = (partes[3] || '').trim();

                if (!codigo || !nombre) return;

                let prod = productos.find(p => p.codigo === codigo);
                if (!prod) {
                    prod = { codigo, nombre, stock: isNaN(stock) ? 0 : stock, unidad, fecha: ahoraTexto() };
                    productos.push(prod);
                } else {
                    prod.nombre = nombre;
                    if (!isNaN(stock)) prod.stock = stock;
                    prod.unidad = unidad;
                    prod.fecha = ahoraTexto();
                }
                procesados++;
            });

            refrescarTablas();
            alert('Carga masiva completada. Registros procesados: ' + procesados);
        }

        // Inicializa tablas vacías al cargar
        window.onload = function () {
            refrescarTablas();
        };
    </script>

</body>
</html>
