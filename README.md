# to-do-app
# Gestor de Tareas en C#  
Descripción  Aplicación de consola para gestionar tareas diarias.  
Funcionalidades  
* Agregar tareas
* * Ver lista de tareas
  * * Marcar como completadas
    * * Eliminar tareas  ## Tecnologías
      * * C#
        * * .NET
 Autor  Marina Godoy

using System;
using System.Collections.Generic;

class Tarea
{
    public string Descripcion { get; set; }
    public bool Completada { get; set; }

    public Tarea(string descripcion)
    {
        Descripcion = descripcion;
        Completada = false;
    }
}

class Program
{
    static List<Tarea> tareas = new List<Tarea>();

    static void Main()
    {
        int opcion;

        do
        {
            Console.WriteLine("\n--- GESTOR DE TAREAS ---");
            Console.WriteLine("1. Agregar tarea");
            Console.WriteLine("2. Ver tareas");
            Console.WriteLine("3. Completar tarea");
            Console.WriteLine("4. Eliminar tarea");
            Console.WriteLine("0. Salir");
            Console.Write("Opción: ");

            opcion = int.Parse(Console.ReadLine());

            switch (opcion)
            {
                case 1:
                    AgregarTarea();
                    break;
                case 2:
                    MostrarTareas();
                    break;
                case 3:
                    CompletarTarea();
                    break;
                case 4:
                    EliminarTarea();
                    break;
            }

        } while (opcion != 0);
    }

    static void AgregarTarea()
    {
        Console.Write("Descripción: ");
        string desc = Console.ReadLine();
        tareas.Add(new Tarea(desc));
    }

    static void MostrarTareas()
    {
        for (int i = 0; i < tareas.Count; i++)
        {
            string estado = tareas[i].Completada ? "[✔]" : "[ ]";
            Console.WriteLine($"{i}. {estado} {tareas[i].Descripcion}");
        }
    }

    static void CompletarTarea()
    {
        MostrarTareas();
        Console.Write("Número de tarea: ");
        int i = int.Parse(Console.ReadLine());
        tareas[i].Completada = true;
    }

    static void EliminarTarea()
    {
        MostrarTareas();
        Console.Write("Número de tarea: ");
        int i = int.Parse(Console.ReadLine());
        tareas.RemoveAt(i);
    }
}
