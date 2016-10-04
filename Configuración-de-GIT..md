Configuración de git.

Github usa la dirección de Email y el name de usuario para operar sobre una cuenta de github.

Hay que establecer el nombre y email en la configuración.
Con el siguiente comando estaríamos cambiandola a nivel global.
git config --global user.email "your_email@example.com"

Si para un proyecto queremos especificar una dirección específica, el comando sería:
git config user.email "your_email@example.com"

El comando git config user.email/git config --global user.email  permite verificar el email establecido.

Lo mismo aplica para el nombre de usuario pero se modifica user.email por user.name.
git config user.name "Billy Everyteen"/git config --global user.name "Billy Everyteen"





