mport json
class libros:
    def __init__(self,titulo,año,cantidad):
        self.titulo= titulo
        self.año= año
        self.cantidad= cantidad
class biblioteca:
    def __init__(self,archivo="biblioteca.json"):
        self.archivo=archivo
        try:
            with open(archivo,"r",encoding="utf-8") as y:
                contenido=y.read().strip()
                self.biblioteca=json.loads(contenido) if contenido else []
        except (FileNotFoundError):
               self.biblioteca=[]
    def guardar(self):
          with open(self.archivo,"w",encoding="utf-8")  as h:
              json.dump(self.biblioteca,h,indent= 4,ensure_ascii=False)  
    def  agregar (self,titulo,año,cantidad): 
           self.biblioteca.append({
           "titulo":titulo,
           "año":año,
           "cantidad":cantidad})
           self.guardar()
           print(f"se agregro {titulo}, {año},{cantidad}")
    def eliminar(self):
         if not self.biblioteca:
              print("no hay libros")
              return
         elim=input("que libro quieres eliminar:").strip().lower()
         for biblioteca in self.biblioteca:
             if biblioteca['titulo'].lower() == elim  :
                 self.biblioteca.remove(biblioteca)
                 self.guardar()
                 print(f"se elimino {elim}")
    def  mostrar(self):
           if not self.biblioteca:
              print("no hay libros")
              return
           for i, elemeto in enumerate(self.biblioteca,start=1):
               print(f"{i}. {elemeto['titulo']} de el año {elemeto['año']} hay: {elemeto['cantidad']} libros ")
    def prestar(self):
         if not self.biblioteca:
              print("no hay libros")
              return
         prestar=input("que libro quieres que te prestemos:").strip().lower()
         for biblioteca in self.biblioteca:
             if biblioteca["titulo"].lower()== prestar:
                 try:
                      cuantos=int(input("cuantos libros quieres:"))
                 except ValueError:
                     print("agregar un numero por fa")
                 if biblioteca['cantidad'] >0 :
                      biblioteca['cantidad'] -= cuantos
                      self.guardar()
                      print(f"se presto {prestar}, {cuantos}")
             else:
                 print("ese libro no esta agregado" )
    def devolver(self):
          delvolvio=input("que libro quieres delvolver:").strip().lower()
          for biblioteca in self.biblioteca:
              if biblioteca["titulo"]== delvolvio:
                    try:
                       cuanto_de=int(input("cuanto devuelve:"))
                    except ValueError:
                        print("pon un numero por fa ")
                    biblioteca["cantidad"] += cuanto_de
                    self.guardar()
                    print(f"listo se guardo ahora hay {biblioteca["cantidad"]}")
 
gestor= biblioteca()                                      
while True:
    print(f"\nBIENVENIDO A EL MENU: ")
    lista=["agregar","eliminar","prestar","devolver","mostrar","salir"]  
    for i, elemento in enumerate(lista,start=1):  
         print(f" {i}.{elemento}")    
    hac=input(f"¿Qué quieres hacer?\n").strip().lower()
    if hac in ["agregar","1"]: 
        titu=input("como se llama el libro:").strip().lower()
        try:
            ao=int(input("de que año es el libro:"))
            cantid=int(input("cuantos quieres agregar:"))
        except ValueError:
             print("agrega un numero por fa ")
        gestor.agregar(titu,ao,cantid)
        
    elif hac in ["eliminar","2"]:
          gestor.eliminar()
    elif hac in ["prestar","3"]:
           gestor.prestar()
    elif  hac in ["delvolver","4"]:
            gestor.devolver()
    elif hac in ["mostrar","5"]:
            gestor.mostrar()
    elif  hac in ["salir","6"]:
         print("adios")
         break
