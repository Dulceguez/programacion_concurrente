1.   a.  Procedure Puente1 is
        
            Task Puente is
                Entry entrarAuto;
                Entry entrarCamioneta;
                Entry entrarCamion;
                Entry salir(peso: IN integer);
            end Puente;

            Task type Auto;
            Task type Camioneta;
            Task type Camion;

            Task Body Auto is
            begin
                Puente.entrarAuto;
                // pasar por puente
                Puente.salir(1);
            end Auto;

            Task Body Camioneta is
            begin
                Puente.entrarCamioneta;
                // pasar por puente
                Puente.salir(2);
            end Camioneta;

            Task Body Camion is
            begin
                Puente.entrarCamion;
                // pasar por puente
                Puente.salir(3);
            end Camion;

            Task Body Puente is
                peso: integer := 0;
            begin
                loop
                    SELECT
                        WHEN (peso < 5)=>
                            ACCEPT entrarAuto DO
                                peso:= peso + 1;
                            END entrarAuto;
                    OR
                        WHEN (peso < 4) =>
                            ACCEPT entrarCamioneta DO
                                peso:= peso + 2;
                            END entrarCamioneta;
                    OR
                        WHEN (peso < 3) =>
                            ACCEPT Camion DO
                                peso:= peso + 1;
                            END entrarCamion;
                    OR
                        ACCEPT salir(pesoSalida: IN integer) => 
                            peso:= peso - pesoSalida;
                        END salir;
                    end SELECT;
                end loop;
            end Puente;
        begin
            null;
        end Puente1;

    b.  Procedure Puente2 is
        
            Task Puente is
                Entry entrarAuto;
                Entry entrarCamioneta;
                Entry entrarCamion;
                Entry salir(peso: IN integer);
            end Puente;

            Task type Auto;
            Task type Camioneta;
            Task type Camion;

            Task Body Auto is
            begin
                Puente.entrarAuto;
                // pasar por puente
                Puente.salir(1);
            end Auto;

            Task Body Camioneta is
            begin
                Puente.entrarCamioneta;
                // pasar por puente
                Puente.salir(2);
            end Camioneta;

            Task Body Camion is
            begin
                Puente.entrarCamion;
                // pasar por puente
                Puente.salir(3);
            end Camion;

            Task Body Puente is
                peso: integer := 0;
            begin
                loop
                    SELECT
                        WHEN ((entrarCamion’count=0) and (peso < 5)) =>
                            ACCEPT entrarAuto DO
                                peso:= peso + 1;
                            END entrarAuto;
                    OR
                        WHEN ((entrarCamion’count=0) and (peso < 4)) =>
                            ACCEPT entrarCamioneta DO
                                peso:= peso + 2;
                            END entrarCamioneta;
                    OR
                        WHEN (peso < 3) =>
                            ACCEPT entrarCamion DO
                                peso:= peso + 1;
                            END entrarCamion;
                    OR
                        ACCEPT salir(pesoSalida: IN integer) => 
                            peso:= peso - pesoSalida;
                        END salir;
                    end SELECT;
                end loop;
            end Puente;
        begin
            null;
        end Puente2; 

2.  a.  Procedure Banco1 is 

            Task Empleado is
                Entry atender(pago: IN int; comprob: OUT texto);
            end Empleado;

            Task type Cliente;
            Task body Cliente is
                comprob: texto;
                dinero: int;
            begin
                dinero = obtenerDinero();
                Empleado.atender(dinero, comprob);
            end Cliente;

            Task body Empleado is
            begin
                loop
                    accept atender(pago: IN int; comprob: OUT texto) do
                        combrob = generarComprobante(pago);
                    end atender;
                end loop;
            end Empleado;

        begin
            null;
        end Banco1;

    b.  Procedure Banco2 is 

            Task Empleado is
                Entry atender(pago: IN int; comprob: OUT texto);
            end Empleado;

            Task type Cliente;
            Task body Cliente is
                comprob: texto;
                dinero: int;
            begin
                dinero = obtenerDinero();
                SELECT
                    Empleado.atender(dinero, comprob);
                OR DELAY 600.0
                    null;
                end SELECT;
            end Cliente;

            Task body Empleado is
            begin
                loop
                    accept atender(pago: IN int; comprob: OUT texto) do
                        combrob = generarComprobante(pago);
                    end atender;
                end loop;
            end Empleado;

        begin
            null;
        end Banco2;

    c.  Procedure Banco3 is 

            Task Empleado is
                Entry atender(pago: IN int; comprob: OUT texto);
            end Empleado;

            Task type Cliente;

            Task body Cliente id
                comprob: texto;
                dinero: int;
            begin
                dinero = obtenerDinero();
                SELECT
                    Empleado.atender(dinero, comprob);
                ELSE
                    null; // se retira
                end SELECT;
            end Cliente;

            Task body Empleado is
            begin
                loop
                    accept atender(pago: IN int; comprob: OUT texto) do
                        combrob = generarComprobante(pago);
                    end atender;
                end loop;
            end Empleado;

        begin
            null;
        end Banco3;

    d.  Procedure Banco4 is 

            Task Empleado is
                Entry atender(pago: IN int; comprob: OUT texto);
            end Empleado;

            Task type Cliente;
            Task body Cliente id
                comprob: texto;
                dinero: int;
            begin
                dinero = obtenerDinero();
                SELECT
                    Empleado.atender(dinero, comprob);
                OR DELAY 600.0

                    SELECT
                        Empleado.atender(dinero, comprob);
                    ELSE
                        null; // se retira
                    end SELECT;

                end SELECT;
            end Cliente;

            Task body Empleado is
            begin
                loop
                    accept atender(pago: IN int; comprob: OUT texto) do
                        combrob = generarComprobante(pago);
                    end atender;
                end loop;
            end Empleado;

        begin
            null;
        end Banco4;

3.  Procedure Comunicacion is

        Task Central is
            Entry proceso1(s: IN text);
            Entry proceso2(s: IN text);
            Entry fin;
        end Central;

        Task Proceso1;
        Task Proceso2;

        Task Timer is
            Entry iniciar;
        end Timer;

        Task body Timer is 
        begin
            loop
                Accept iniciar;
                DELAY 180.0;
                Central.fin;
            end loop; 
        end Timer;

        Task Body Proceso1 is
            senial = text;
        begin
            loop
                senial = generarSenial();
                SELECT
                    Central.proceso1(senial);
                OR DELAY 120.0
                    NULL;
                end SELECT;
            end loop;

        end Proceso1;

        Task Body Proceso2 is
            senial = text;
        begin
            senial = generarSenial();
            loop
                SELECT 
                    Central.proceso2(senial);
                    senial = generarSenial();
                OR DELAY 60.0
                    null;
                end SELECT;
            end loop;
        end Proceso2;

        Task Body Central is
            finalizar: boolean;
        begin
            Accept proceso1(s: IN text);
            loop
                SELECT
                    Accept proceso1(s: IN text);
                OR
                    Accept proceso2(s: IN text);
                    Timer.iniciar;
                    finalizar:= false;
                    while (not finalizar) loop
                        SELECT
                            WHEN (fin’COUNT = 0) =>
                                Accept proceso2(s: IN text);
                            OR
                                Accept fin DO
                                    finalizar := true;
                                end fin;
                        end SELECT;
                    end loop;
                end SELECT;
            end loop;
        end Central;
    begin
        null;
    end Comunicacion;

4.  Procedure Calculo is 

        Task Coordinador is
            Entry hacerCalculo;
            Entry resultado(res: IN integer);
        end Coordinador;

        Task type Worker is
            Entry iden(pos: in integer);
        end Worker;
        arrWorker: array(1..10) of Worker;

        Task Body Worker is
            id: integer;
            vector: array(1..100000) of integer;
            sum: integer := 0;
            promedio_local: integer := 0;
        begin
            Accept iden(pos: in integer) do
                id := pos;
            end iden;
            Coordinador.hacerCalculo;
            
            for i in 1..100000 loop
                sum := sum + vector(i);
            end loop;
            promedio_local := sum / 100000;

            Coordinador.resultado(promedio_local);
        end Worker;

        Task body Coordinador is 
            promedio: integer := 0;
        begin
            for i = 1..20 loop
                SELECT
                    Accept hacerCalculo;
                OR
                    Accept resultado(res:IN integer);
                    promedio = promedio + res;
                end SELECT;
            end loop; 
            
            promedio = promedio / 10;
        end Coordinador;
    begin
        for i = 1 to 10 loop
            arrWorker(i).iden(i);
        end loop;
    end Calculo;

5.  Procedure Clinica is

        Task Medico is
            Entry PedidoPersona(pedido: IN texto);
            Entry PedidoEnfermera(pedido: IN texto);
        end Medico;

        Task Consultorio is
            Entry dejarNota(nota: IN texto);
            Entry pedirNota(nota: IN OUT texto);
        end Consultorio;
        
        Task type Enfermera;
        vecEnfermeras: array(1..E) of Enfermera;

        Task type Persona;
        vecPersonas: array(1..P) of Persona;

        Task body Persona is
            pedido: text;
        begin
            pedido := generarPedido();
            select
                Medico.PedidoPersona(pedido);
            or delay 300.0
                select
                    Medico.PedidoPersona(pedido);
                or delay 600.0
                    select
                        Medico.PedidoPersona(pedido);
                    else 
                        null; // se enoja y se va
                    end select;
                end select;
            end select;    
        end Persona;

        Task body Enfermera is
            nota, pedido: texto;
        begin
            loop 
                // trabajando
                pedido := generarPedido();  
                select
                    Medico.PedidoEnfermera(pedido);
                else
                    nota := escribirNota();
                    Consultorio.dejarNota(nota);
                end select;
            end loop;
        end Enfermera;

        Task body Consultorio is
            cola notas;
        begin
            loop
                select
                    Accept dejarNota(nota: IN texto) do
                        push(notas, nota);
                    end dejarNota;
                OR
                    when (not empty(cola)) =>
                        Accept pedirNota(nota: IN OUT texto) do
                            nota := pop(notas);
                        end pedirNota;
                end select;
            end loop;
        end Consultorio;

        Task body Medico is
            nota: texto;
        begin
            loop
                select
                    Accept PedidoEnfermera(pedido: IN texto) do
                        atenderPedido(pedido);
                    end PedidoEnfermera;
                or
                    when (PedidoEnfermera'count = 0) =>
                        Accept PedidoPersona(pedido: IN texto) do
                            atenderPedido(pedido);
                        end PedidoPersona;
                else
                    select
                        Consultorio.pedirNota(nota);
                        atenderPedido(nota);
                    else
                        null; // no hay notas
                    end select;
                end select;
            end loop;
        end Medico;
    begin
        null;
    end Clinica;