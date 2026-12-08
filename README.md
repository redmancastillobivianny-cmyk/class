# class
import tkinter as tk
from tkinter import ttk, messagebox

class FormularioRegistro:
    def __init__(self, root):
        self.root = root
        self.root.title("Formulario de Registro de Estudiantes")
        self.root.geometry("620x680")
        self.root.resizable(False, False)
        self.root.configure(bg="#f2f2f2")

        # Variables
        self.var_nombre = tk.StringVar()
        self.var_apellido = tk.StringVar()
        self.var_correo = tk.StringVar()
        self.var_genero = tk.StringVar(value="Femenino")
        self.var_carrera = tk.StringVar()
        self.var_terminos = tk.BooleanVar(value=False)
        self.var_noticias = tk.BooleanVar(value=False)
        self.var_beca = tk.BooleanVar(value=False)

        self.crear_interfaz()

    def crear_interfaz(self):
        # Título - fila 0
        titulo = tk.Label(self.root, text="REGISTRO DE ESTUDIANTES",
                          font=("Arial", 16, "bold"), bg="#f2f2f2", fg="#2c3e50")
        titulo.grid(row=0, column=0, columnspan=2, pady=(20, 5), sticky="n")

        subtitulo = tk.Label(self.root, text="Completa todos los campos del formulario",
                             font=("Arial", 10), bg="#f2f2f2", fg="gray")
        subtitulo.grid(row=1, column=0, columnspan=2, pady=(0, 15), sticky="n")

        # --- DATOS PERSONALES ---
        tk.Label(self.root, text="Datos Personales", font=("Arial", 11, "bold"),
                 bg="#f2f2f2", fg="#2c3e50").grid(row=2, column=0, columnspan=2, sticky="w", padx=30, pady=(5, 5))

        # Nombre - fila 3
        tk.Label(self.root, text="Nombre:", bg="#f2f2f2").grid(row=3, column=0, sticky="e", padx=30, pady=5)
        tk.Entry(self.root, textvariable=self.var_nombre, width=40).grid(row=3, column=1, sticky="w", padx=10, pady=5)

        # Apellido - fila 4
        tk.Label(self.root, text="Apellido:", bg="#f2f2f2").grid(row=4, column=0, sticky="e", padx=30, pady=5)
        tk.Entry(self.root, textvariable=self.var_apellido, width=40).grid(row=4, column=1, sticky="w", padx=10, pady=5)

        # Correo - fila 5
        tk.Label(self.root, text="Correo:", bg="#f2f2f2").grid(row=5, column=0, sticky="e", padx=30, pady=5)
        tk.Entry(self.root, textvariable=self.var_correo, width=40).grid(row=5, column=1, sticky="w", padx=10, pady=5)

        # --- RADIOBUTTON: Género - fila 6 ---
        tk.Label(self.root, text="Género:", bg="#f2f2f2").grid(row=6, column=0, sticky="e", padx=30, pady=5)
        frame_genero = tk.Frame(self.root, bg="#f2f2f2")
        frame_genero.grid(row=6, column=1, sticky="w", padx=10, pady=5)

        tk.Radiobutton(frame_genero, text="Femenino", variable=self.var_genero, value="Femenino",
                        bg="#f2f2f2", command=self.cambiar_genero).grid(row=0, column=0, sticky="w")
        tk.Radiobutton(frame_genero, text="Masculino", variable=self.var_genero, value="Masculino",
                        bg="#f2f2f2", command=self.cambiar_genero).grid(row=0, column=1, sticky="w", padx=10)
        tk.Radiobutton(frame_genero, text="Otro", variable=self.var_genero, value="Otro",
                        bg="#f2f2f2", command=self.cambiar_genero).grid(row=0, column=2, sticky="w", padx=10)

        self.lbl_genero = tk.Label(self.root, text="Seleccionaste: Femenino", font=("Arial", 8, "italic"),
                                    bg="#f2f2f2", fg="gray")
        self.lbl_genero.grid(row=7, column=1, sticky="w", padx=10)

        # --- COMBOBOX: Carrera - fila 8 ---
        tk.Label(self.root, text="Carrera:", bg="#f2f2f2").grid(row=8, column=0, sticky="e", padx=30, pady=5)
        self.combo_carrera = ttk.Combobox(self.root, textvariable=self.var_carrera, width=37, state="readonly")
        self.combo_carrera["values"] = ("Ingeniería en Sistemas", "Administración de Empresas",
                                       "Derecho", "Medicina", "Psicología", "Contabilidad", "Educación")
        self.combo_carrera.grid(row=8, column=1, sticky="w", padx=10, pady=5)
        self.combo_carrera.bind("<<ComboboxSelected>>", self.carrera_seleccionada)
        self.combo_carrera.set("Selecciona tu carrera")

        # --- LISTBOX: Materias - fila 9 y 10 ---
        tk.Label(self.root, text="Materias a cursar:", bg="#f2f2f2").grid(row=9, column=0, sticky="ne", padx=30, pady=5)

        frame_lista = tk.Frame(self.root, bg="#f2f2f2")
        frame_lista.grid(row=9, column=1, rowspan=2, sticky="w", padx=10, pady=5)

        self.listbox = tk.Listbox(frame_lista, width=38, height=5, selectmode=tk.MULTIPLE, exportselection=False)
        materias = ["Programación I", "Matemática Discreta", "Base de Datos", "Redes",
                    "Inglés", "Ética Profesional", "Estadística", "Diseño Web"]
        for m in materias:
            self.listbox.insert(tk.END, m)
        self.listbox.grid(row=0, column=0, sticky="w")

        tk.Button(frame_lista, text="Ver materias seleccionadas", command=self.mostrar_materias,
                  bg="#3498db", fg="white").grid(row=1, column=0, sticky="ew", pady=(5, 0))

        self.lbl_materias = tk.Label(self.root, text="", font=("Arial", 8, "italic"),
                                     bg="#f2f2f2", fg="gray", wraplength=300, justify="left")
        self.lbl_materias.grid(row=11, column=1, sticky="w", padx=10)

        # --- CHECKBUTTON: Opciones - fila 12 ---
        tk.Label(self.root, text="Opciones adicionales:", font=("Arial", 11, "bold"),
                 bg="#f2f2f2", fg="#2c3e50").grid(row=12, column=0, columnspan=2, sticky="w", padx=30, pady=(15, 5))

        tk.Checkbutton(self.root, text="Acepto los términos y condiciones",
                       variable=self.var_terminos, bg="#f2f2f2").grid(row=13, column=0, columnspan=2, sticky="w", padx=50, pady=2)
        tk.Checkbutton(self.root, text="Deseo recibir noticias y avisos por correo",
                       variable=self.var_noticias, bg="#f2f2f2").grid(row=14, column=0, columnspan=2, sticky="w", padx=50, pady=2)
        tk.Checkbutton(self.root, text="Solicitar beca estudiantil",
                       variable=self.var_beca, bg="#f2f2f2").grid(row=15, column=0, columnspan=2, sticky="w", padx=50, pady=2)

        # --- BOTONES - fila 16 ---
        frame_botones = tk.Frame(self.root, bg="#f2f2f2")
        frame_botones.grid(row=16, column=0, columnspan=2, pady=20)

        tk.Button(frame_botones, text="Registrar", width=15, bg="#27ae60", fg="white",
                  font=("Arial", 10, "bold"), command=self.registrar).grid(row=0, column=0, padx=10)
        tk.Button(frame_botones, text="Limpiar", width=15, bg="#e67e22", fg="white",
                  font=("Arial", 10, "bold"), command=self.limpiar).grid(row=0, column=1, padx=10)
        tk.Button(frame_botones, text="Salir", width=15, bg="#e74c3c", fg="white",
                  font=("Arial", 10, "bold"), command=self.salir).grid(row=0, column=2, padx=10)

    # --- FUNCIONES / EVENTOS ---
    def cambiar_genero(self):
        self.lbl_genero.config(text=f"Seleccionaste: {self.var_genero.get()}")

    def carrera_seleccionada(self, event):
        messagebox.showinfo("Carrera seleccionada", f"Has seleccionado:\n{self.var_carrera.get()}")

    def mostrar_materias(self):
        seleccion = [self.listbox.get(i) for i in self.listbox.curselection()]
        if not seleccion:
            messagebox.showwarning("Sin selección", "Debes seleccionar al menos una materia.")
            self.lbl_materias.config(text="")
        else:
            texto = "Materias: " + ", ".join(seleccion)
            self.lbl_materias.config(text=texto)
            messagebox.showinfo("Materias seleccionadas", texto)

    def registrar(self):
        if not self.var_nombre.get().strip() or not self.var_apellido.get().strip() or not self.var_correo.get().strip():
            messagebox.showerror("Error", "Por favor completa Nombre, Apellido y Correo.")
            return
        if "@" not in self.var_correo.get():
            messagebox.showerror("Error", "El correo debe contener @")
            return
        if self.var_carrera.get() == "" or self.var_carrera.get() == "Selecciona tu carrera":
            messagebox.showwarning("Advertencia", "Debes seleccionar una carrera.")
            return
        if not self.listbox.curselection():
            messagebox.showwarning("Advertencia", "Debes seleccionar al menos una materia.")
            return
        if not self.var_terminos.get():
            messagebox.showwarning("Advertencia", "Debes aceptar los términos y condiciones.")
            return

        materias = [self.listbox.get(i) for i in self.listbox.curselection()]
        resumen = (f"Nombre: {self.var_nombre.get()} {self.var_apellido.get()}\n"
                   f"Correo: {self.var_correo.get()}\n"
                   f"Género: {self.var_genero.get()}\n"
                   f"Carrera: {self.var_carrera.get()}\n"
                   f"Materias: {', '.join(materias)}\n"
                   f"Noticias: {'Sí' if self.var_noticias.get() else 'No'} | Beca: {'Sí' if self.var_beca.get() else 'No'}")

        confirmar = messagebox.askyesno("Confirmar registro", f"¿Deseas registrar estos datos?\n\n{resumen}")
        if confirmar:
            messagebox.showinfo("Éxito", "¡Estudiante registrado correctamente!")
            self.limpiar()

    def limpiar(self):
        self.var_nombre.set("")
        self.var_apellido.set("")
        self.var_correo.set("")
        self.var_genero.set("Femenino")
        self.lbl_genero.config(text="Seleccionaste: Femenino")
        self.combo_carrera.set("Selecciona tu carrera")
        self.listbox.selection_clear(0, tk.END)
        self.lbl_materias.config(text="")
        self.var_terminos.set(False)
        self.var_noticias.set(False)
        self.var_beca.set(False)

    def salir(self):
        if messagebox.askyesno("Salir", "¿Seguro que deseas salir?"):
            self.root.destroy()

if __name__ == "__main__":
    root = tk.Tk()
    app = FormularioRegistro(root)
    root.mainloop()
