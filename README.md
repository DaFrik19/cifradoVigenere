Hola prof, aquí está la explicación del código

---
Se fuerza al texto a ser mayusculas, luego en el for se usa ord para 
obtener el valor ascii del caractér y se le resta 65 para obtener el 
valor que se va a usar en la ecuación. En la clave se usa "% len(clave)"
para que en caso de que sea más largo el mensaje que la clave se repita
por toda la duración del mensaje.
```
def vigenere(texto, clave, modo):
    resultado = []
    clave = clave.upper()
    texto = texto.upper()
    indice_clave = 0

    for char in texto:
        if char.isalpha():
            val_texto = ord(char) - ord('A')
            val_clave = ord(clave[indice_clave % len(clave)]) - ord('A')
```
---
Después va a comprar el modo que se esta usando, junto con la ecuación 
correspondiente y regresará el valor del caractér cifrado
```
            if modo == 'cifrar':
                nuevo_val = (val_texto + val_clave) % 26
            else:
                nuevo_val = (val_texto - val_clave + 26) % 26

            resultado.append(chr(nuevo_val + ord('A')))
            indice_clave += 1
        else:
            resultado.append(char)

    return "".join(resultado)

```
---
Se crea el bucle para el menú, las opciones de cada modo, y un break.
También se establece un modo con ell cuál se puede saber si se cifra 
o decifra. Si el contenido incluye números no lo va a aceptar. Una vez
esté cifrado o decifrado al presionar enter vas a regresar al menú
```
def ejecutar_programa():
    while True:
        print("\n" + "="*25)
        print("   MENÚ VIGENÈRE")
        print("="*25)
        print("1. Cifrar mensaje")
        print("2. Descifrar mensaje")
        print("3. Salir")

        opcion = input("\nSelecciona una opción (1-3): ")

        if opcion == '3':
            print("¡Proceso finalizado. Hasta pronto!")
            break

        if opcion in ['1', '2']:
            msg = input("Introduce el mensaje: ")
            key = input("Introduce la clave (solo letras): ")


            if not key.isalpha():
                print("\n[!] Error: La clave debe contener solo letras.")
                continue

            modo = 'cifrar' if opcion == '1' else 'descifrar'
            resultado = vigenere(msg, key, modo)

            print(f"\n>>> RESULTADO ({modo.upper()}): {resultado}")
            input("\nPresiona Enter para volver al menú...")
        else:
            print("\n[!] Opción no válida, intenta de nuevo.")
```
---
Ejecuta el programa
```
if __name__ == "__main__":
    ejecutar_programa()
```


