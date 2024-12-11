

### **Ramas Principales**

1. **`main`**: Código estable listo para producción.
2. **`develop`**: Código en desarrollo, base para nuevas funcionalidades.

### **Ramas Secundarias**

- **`feature/<nombre-funcionalidad>`**: Ramas específicas para desarrollar nuevas funcionalidades.

### **Flujo de Trabajo**

1. Crear una rama para la funcionalidad:
    
    ```
    git checkout develop
    git pull origin develop
    git checkout -b feature/<nombre-funcionalidad>
    ```
    
2. Realizar cambios, hacer commits:
    
    ```
    git add .
    git commit -m "[Feature] Descripción del cambio"
    ```
    
3. Subir la rama al repositorio:
    
    ```
    git push -u origin feature/<nombre-funcionalidad>
    ```
    
4. Crear un Pull Request (PR) hacia `develop`.
5. Revisar, aprobar y fusionar el PR.
6. Fusionar `develop` a `main` para el despliegue final:

```
git checkout main
git pull origin main
git merge develop
git push origin main
```