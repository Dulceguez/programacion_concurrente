## Pasaje de Mensajes Asincronico

1.  a.  chan Cola(int);

        Process Cliente[id=0..N-1]{
            send Cola(id);
        }
        
        Process Empleado {
            int id;
            while (true) {
                receive Cola(id);
                atenderCliente(id);    
            }
        }

    b.  chan Cola(int);

        Process Cliente[id=0..N-1]{
            send Cola(id);
        }
        
        Process Empleado[id=0..1] {
            int id;
            for int i = 0..N-1 {
                receive Cola(id);
                atenderCliente(id);    
            }
        }

    c.  Si, es posible resolverlo sin un proceso adicional
        (como Coordinador) pero esto generaria dos problemas:

        * Si 2 empleados pregunten al mismo tiempo si empty 
        simultaneamente cuando la cola esta vacia, ambos 
        recibiran un resultado verdadero que generaria que ambos
        intentaran hacer un recibir: uno tomara el mensaje y el
        otro quedara bloqueado indefinidamente.
        
        * Para que los empleados se enteren cuando llega un 
        Cliente, deben consultar el estado del canal constantemente
        esto genera busy waiting.

        chan Cola(int);
        chan Pedido(int);
        chan Siguiente[2](int);

        Process Cliente[id=0..N-1]{
            send Cola(id);
        }
        
        Process Coordinador {
            int idE, idC;

            while(true){
                receive Pedido(idE);
                
                if(empty(Cola)) idC= -1
                else receive Cola(idC)

                send Siguiente[idE](idC);
            }
        }

        Process Empleado[id=0..1] {
            int idC;
            while(true){
                send Pedido(id);
                receive Siguiente[id](idC)

                if(idC <> -1) atenderCliente(idC)
                else delay(900); // realiza tareas administrativas
            }
        }

2.  chan cola(int);
    chan colaCaja[P](int);
    chan comprobante[P](texto);
    chan cajas[5](int, double);
    chan fin(int);
    chan hayPedido(boolean);

    Process Caja[id=0..4]{
        int idC;
        texto comp;
        double monto;

        while(true) {
            receive cajas[id](idC, monto);
            comprobante = cobrar(monto);
            send comprobante[idC](comp);
        }
    }

    Process Coordinador {
        int[5] contador = ([5] 0);
        int idC, caja_libre, id_min;
        boolean ok;

        while (true) {
            receive hayPedido(ok);

            if (not empty (cola)) ->
                receive cola(idC);

                id_min = calcularMinimo(contador);
                // le mando la caja al cliente
                send colaCaja[idC](id_min); 
                contador[id_min] ++;

            ◻ (not empty(fin)) and (empty(cola)) ->
                receive fin(caja_libre) 
                contador[caja_libre] --;
            fi
        }
    }

    Process Cliente[id=0..P-1]{
        int caja;
        double monto = obtenerMonto();
        texto comp;

        // send hayPedido(true); para que lo envio??
        send cola(id);
        receive colaCaja[id](caja);
        send cajas[caja](id, monto);
        receive comprobante[id](comp);
        send hayPedido(true);
        send fin(caja);
    }

3.  chan hayPedido(int);
    chan pedidosNuevos(int, texto);
    chan siguiente(int);
    chan siguiente[3](int, texto);
    chan pedidosParaCocina(int, texto);
    chan comidaLista[C](texto);

    Process Coordinador {
        int idC, idV;
        texto pedido;
        
        while (true) {
            receive hayPedido(idV);

            if (not empty(pedidosNuevos)) 
                receive pedidosNuevos(idC, pedido)
                
            else {
                idC = -1;
                pedido = "VACIO";
            }
            send siguiente[idV](idC, pedido);
        }
    }

    Process Vendedor[id=0..2] {
        int idC;
        texto pedido;

        while (true) {
            send hayPedido(id);
            receive siguiente[id](idC, pedido);

            if (idC <> -1) {
                send pedidosParaCocina(idC, pedido);

            ◻ reponerBebidas(); // de 1 a 3 minutos

            end if
        }
    }

    Process Cocinero[id=0..1] {
        int idC;
        texto pedido, comida;

        while (true) {
            receive pedidosParaCocina(idC, pedido);

            comida = cocinar(pedido);

            send comidaLista[idC](comida);
        }
    }

    Process Cliente[id=0..C-1] {
        texto miComida;
        texto pedido = generarPedido();

        send pedidosNuevos(id, pedido);
        receive comidaLista[id](miComida);
    }

4.  chan aviso(int);
    chan fila(int);
    chan filaFinCabina(int, int);
    chan usarCabina[N](int);
    chan tickets[N](texto);

    Process Cliente[id=0..N-1] {
        int cabina;
        texto ticket;

        send fila(id);
        receive usarCabina[id](cabina);
        // usando cabina
        send filaFinCabina(id, cabina);
        receive tickets[id](ticket);
    }

    Process Empleado {
        int cabina, idC;
        texto ticket;
        cola cabinasLibres = (1,2,3,4,5,6,7,8,9,10);

        while(true) {
            receive Aviso(ok);

            if (not empty(filaFinCabina)) ->
                receive filaFinCabina(idC, cabina); 
                push(cabinasLibres(cabina));
                ticket = Cobrar();
                receive tickets[idC](ticket);

            □ (not empty(fila) and (empty(filaFinCabina))) ->
                receive fila(idC);
                send usarCabina[idC](pop(cabinasLibres));
            fi
        }

    }

5.  a.  chan documentoAImprimir(texto);
        
        Process Impresora[id=0..2]{
            texto docu;

            while (true) {
                receive documentoAImprimir(docu);
                imprimir(docu);
            }
        }

        Process Administrativo[id=0..N-1]{
            texto docu;

            while (true) {
                docu = seleccionarDocumento();
                send documentoAImprimir(docu);
            }
        }

    b.  chan documentoAImprimir(texto);
        chan documentoConPrioridad(texto);
        chan siguiente[3](texto);
        chan pedido(int);

        Process Coordinador {
            texto docu;
            int idI;

            while (true) {
                receive pedido(idI);

                if (not empty(documentoConPrioridad)) ->
                    receive documentoConPrioridad(docu);
                
                □ (not empty(documentoAImprimir) and empty(documentoConPrioridad))->
                    receive documentoAImprimir(docu);
                fi
                send siguiente[idI](docu);
            }
        }

        Process Impresora[id=0..2]{
            texto docu;

            while (true) {
                send pedido(id);
                receive siguiente[id](docu);
                
                imprimir(docu);
            }
        }

        Process Administrativo[id=0..N-1]{
            texto docu;

            while (true) {
                docu = seleccionarDocumento();
                send documentoAImprimir(docu);
            }
        }

        Process DirectorDeOficina {
            texto docu;

            while (true) {
                docu = seleccionarDocumento();
                send documentoConPrioridad(docu);
            }
        }

    c.  chan documentoAImprimir(texto);
        chan siguiente[3](texto);
        chan aviso(int);

        Process Coordinador {
            int idI;
            texto docu;

            for i = 1 to N * 10 {
                receive aviso(idI);
                receive documentoAImprimir(docu);
                send siguiente[idI](docu);
            }

            for i = 1 to 3 { 
                receive aviso(idI);
                send siguiente[idI]("VACIO");
            }
        }

        Process Impresora[id=0..2]{
            texto docu;
            boolean seguir = true;
            
            while (seguir) {
                send aviso(id);
                receive siguiente[id](docu);
                if (docu <> "VACIO") {
                    imprimir(docu);
                } else seguir = false;
            }
        }

        Process Administrativo[id=0..N-1]{
            texto docu;

            for i = 1 to 10 {
                docu = seleccionarDocumento();
                send documentoAImprimir(docu);
            }
        }
    
    d.  chan documentoAImprimir(texto);
        chan documentoConPrioridad(texto);
        chan siguiente[3](texto);
        chan pedido(int);

        Process Coordinador {
            texto docu;
            int idI;

            for i = 0 to N * 10 { // modificar el for
                receive pedido(idI);
                
                if (not empty(documentoConPrioridad)) ->
                    receive documentoConPrioridad(docu);
                
                □ (not empty(documentoAImprimir) and empty(documentoConPrioridad))->
                    receive documentoAImprimir(docu);
                fi

                send siguiente[idI](docu);
            }

            for i = 1 to 3 {
                receive pedido(idI);
                send siguiente[idI]("VACIO");
            }
        }

        Process Impresora[id=0..2]{
            texto docu;
            boolean seguir = true;

            while (seguir) {
                send pedido(id);
                receive siguiente[id](docu);
                if (docu <> "VACIO"){
                    imprimir(docu);
                } else seguir = false;
            }
        }

        Process Administrativo[id=0..N-1]{
            texto docu;

            for i = 1 to 10 {
                docu = seleccionarDocumento();
                send documentoAImprimir(docu);
            }
        }

        Process DirectorDeOficina {
            texto docu;

            for i = 1 to 10 {
                docu = seleccionarDocumento();
                send documentoConPrioridad(docu);
            }
        }
---

## Pasaje de Mensajes Sincronico

1.  b.  Process Analizador {
            texto url, Res;

            while (true) {
                Examinador[*]?notificar_sospechoso(url);
                Res = hacerPrueba(url);

            }
        }

        Process Examinador[id=0..R-1] {
            texto url;

            while (true){
                direc = buscarSitioWebInfectado();
                Analizador!notificar_sospechoso(url);
            }
        }

    c.  Process Admin {
            cola buffer; 
            texto url;

            do Examinador[*]?notificar_sospechoso(url) -> push (buffer, url);
            □ not empty(buffer); Analizador?pedido() ->
                    Analizador!recibirAlerta(pop(buffer));
        }
    
        Process Analizador {
            texto url, Res;

            while (true) {
                Admin!pedido();
                Admin?recibirAlerta(url);
                Res = hacerPrueba(url);

            }
        }

        Process Examinador[id=0..R-1] {
            texto url;

            while (true){
                direc = buscarSitioWebInfectado();
                Admin!notificar_sospechoso(url);
            }
        }

2.  Process Empleado1 {
        texto ADN;

        while (true) {
            ADN = prepararMuestra();
            Admin!enviarMuestra(ADN);
        }
    }

    Process Admin {
        cola buffer;
        texto ADN;

        do Empleado1?enviarMuestra(ADN) -> push(buffer, ADN);
        
        □ not empty(buffer); Empleado2?pedido() ->
                            Empleado2!muestra(pop(buffer));
    }

    Process Empleado2 {
        texto ADN, setAnalisis, resAnalisis;

        while (true) {
            Admin!pedido();
            Admin?muestra(ADN);

            setAnalisis = armarSet(ADN);

            Empleado3!enviarSet(setAnalisis);
            Empleado3?analisis(resAnalisis);
        }
    }

    Process Empleado3 {
        texto setAnalisis, resAnalisis;

        while (true) {
            Empleado2?enviarSet(setAnalisis);

            resAnalisis = realizarAnalisis(setAnalisis);
            
            Empleado2!analisis(resAnalisis);
        }
    }

3.  a.  Process Admin {
            cola fila;
            texto examen;
            int idA, cant = 0;

            while (cant < N*2){
                if Alumno[*]?entregarExamen(idA, examen) -> push(fila,(idA, examen));
               
                □ not empty (fila); Profesor?pedido() ->
                                    Profesor!enviarExamen(pop(fila,(idA, examen)))
                                    cant ++;
            }
        }

        Process Profesor {
            texto examen;
            int nota, idA;

            for i = 1..N {
                Admin!pedido();
                Admin?enviarExamen(idA, examen);
                nota = corregirExamen(examen);
                Alumno[idA]!enviarNota(nota);
            }
        }
        
        Process Alumno[id=0..N-1] {
            texto examen;
            int nota;

            examen = resolverExamen();
            Admin!entregarExamen(id, examen);
            Profesor?recibirNota(nota);
        }

    b.  Process Admin {
            cola fila;
            texto examen;
            int idA, idP;

            while (cant < N*2){
                do Alumno[*]?entregarExamen(idA, examen) -> push(fila,(idA, examen));
                
                □ not empty (fila); Profesor[*]?pedido(idP) ->
                                    Profesor[idP]!enviarExamen(pop(fila,(idA, examen)));
                                    cant ++;
            }
            for i = 1 to P {
                Profesor[*]?pedido(idP);
                Profesor[idP]!enviarExamen(-1, "VACIO");
            }
        }

        Process Profesor[id=0..P-1] {
            texto examen;
            int nota, idA;
            boolean seguir = true;

            while (seguir) {
                Admin!pedido(id);
                Admin?enviarExamen(idA, examen);
                if (idA <> -1) {
                    nota = corregirExamen(examen);
                    Alumno[idA]!enviarNota(nota);
                
                } else seguir = false;
            }
        }
        
        Process Alumno[id=0..N-1] {
            texto examen;
            int nota;

            examen = resolverExamen();
            Admin!entregarExamen(id, examen);
            Profesor?recibirNota(nota);
        }

    c.  Process Admin {
            cola fila;
            texto examen;
            int idA, idP, i;

            for i = 1 to N {
                Alumno[*]?llegue();
            }

            for i = 0 to N-1 {
                Alumno[i]!comenzar();
            }

            while (cant < N*2){
                do Alumno[*]?entregarExamen(idA, examen) -> push(fila,(idA, examen));
                
                □ not empty (fila); Profesor[*]?pedido(idP) ->
                                    Profesor[idP]!enviarExamen(pop(fila,(idA, examen)));
                                    cant ++;
            }

            for i = 1 to P {
                Profesor[*]?pedido(idP);
                Profesor[idP]!enviarExamen(-1, "VACIO");
            }
        }

        Process Profesor[id=0..P-1] {
            texto examen;
            int nota, idA;
            boolean seguir = true;

            while (seguir) {
                Admin!pedido(id);
                Admin?enviarExamen(idA, examen);
                if (idA <> -1) {
                    nota = corregirExamen(examen);
                    Alumno[idA]!enviarNota(nota);
                
                } else seguir = false;
            }
        }
        
        Process Alumno[id=0..N-1] {
            texto examen;
            int nota;

            Admin!llegue();
            Admin?comenzar();

            examen = resolverExamen();
            
            Admin!entregarExamen(id, examen);
            Profesor?recibirNota(nota);
        }
    
4.  a.  Process SimuladorDeVuelo {
            int idP;

            while (true) {
                Empleado!libre();
                Empleado?siguiente(idP);
                Persona[idP]!acceder();
                Persona[idP]?retirarse();
            }
        }

        Process Empleado {
            int idP;

            while (true) {
                SimuladorDeVuelo?libre();
                Persona[*]?esperarAcceso(idP);
                SimuladorDeVuelo!siguiente(idP);
            }
        }

        Process Persona[id=0..P-1]{
            Empleado!esperarAcceso(id);
            SimuladorDeVuelo?acceder();
            
            // usando simulador

            SimuladorDeVuelo!retirarse();
        }

    b.  Process SimuladorDeVuelo {
            int idP;

            while (true) {
                Empleado!libre();
                Empleado?siguiente(idP);
                Persona[idP]!acceder();
                Persona[idP]?retirarse();
            }
        }

        Process Empleado {
            int idP = 0;

            while (true) {
                SimuladorDeVuelo?libre();
                Persona[idP]?esperarAcceso(idP); // sacar el idP
                SimuladorDeVuelo!siguiente(idP);
                idP++;
            }
        }

        Process Persona[id=0..P-1]{
            Empleado!esperarAcceso(id);
            SimuladorDeVuelo?acceder();
            
            // usando simulador

            SimuladorDeVuelo!retirarse();
        }

    c)  Process SimuladorDeVuelo {
            int idP;

            while (true) {
                Empleado!libre();
                Empleado?siguiente(idP);
                Persona[idP]!acceder();
                Persona[idP]?retirarse();
            }
        }

        Process Empleado {
            int idP;
            cola fila;

            do Persona[*]?esperarAcceso(idP) -> push(fila,(idP));

            □ not empty(fila); SimuladorDeVuelo?libre() ->
                                    SimuladorDeVuelo!siguiente(pop(fila));
            od            
        }

        Process Persona[id=0..P-1]{
            Empleado!esperarAcceso(id);
            SimuladorDeVuelo?acceder();
            
            // usando simulador

            SimuladorDeVuelo!retirarse();
        }

5.  Process MaquinaDeGaseosas {
        int idE;

        while (true) {
            Admin!libre();
            Admin?siguiente(idE);
            Espectador[idE]!usar();
            Espectador[idE]?finUso();
        }
    }

    Process Admin {
        cola fila;
        int idE;

        do Espectador[*]?pedido(idE) -> push(fila, idE);

        □ not empty(fila); MaquinaDeGaseosas?libre() ->
                        MaquinaDeGaseosas!siguiente(pop(fila));
    }
    
    Process Espectador[id=0..E-1] {
        Admin!pedido(id);
        MaquinaDeGaseosas?usar();

        // sacando gaseosa

        MaquinaDeGaseosas!finUso();
    }