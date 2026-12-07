Reto ScreenPlay
Descripción
Proyecto de automatización de pruebas desarrollado utilizando el patrón Screenplay y Serenity BDD. Este proyecto tiene como objetivo validar funcionalidades de una aplicación web mediante escenarios automatizados, garantizando la calidad y el correcto funcionamiento del sistema.

Tecnologías Utilizadas
Java 21
Serenity BDD
Screenplay Pattern
Gradle
JUnit
Selenium WebDriver
Git
GitHub
Jenkins (Opcional para integración continua)
Estructura del Proyecto
Reto_ScreenPlay
│
├── src
│   ├── main
│   └── test
│
├── gradle
├── build
├── target
├── history
│
├── build.gradle
├── settings.gradle
├── serenity.properties
├── gradlew
├── gradlew.bat
└── README.md
Prerrequisitos
Antes de ejecutar el proyecto asegúrese de tener instalado:

JDK 21 o superior
Gradle 8.x (opcional, el proyecto incluye Gradle Wrapper)
Git
Navegador Google Chrome
ChromeDriver compatible con la versión instalada del navegador
Clonar el Repositorio
git clone https://github.com/dflorezb/Reto2_Screenplay_DanyF.git
Ingresar al directorio del proyecto:

cd Reto_ScreenPlay
Ejecución de las Pruebas
Ejecutar todas las pruebas
Windows:

gradlew clean test

Una vez finalizada la ejecución, los reportes de Serenity estarán disponibles en:

target/site/serenity
Abrir el archivo:

index.html
para visualizar el detalle de la ejecución.

Patrón de Diseño
El proyecto implementa el patrón Screenplay, 

El proyecto puede ejecutarse desde Jenkins mediante un Pipeline similar al siguiente:

pipeline {

    agent any

    stages {
        stage('Clean Workspace') {
            steps {
                deleteDir()
            }
        }
        stage('Checkout') {
            steps {
                git 'https://github.com/dflorezb/Reto2_Screenplay_DanyF'
            }
        }

        stage('Build') {
            steps {
                bat 'gradlew.bat clean build'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'gradlew.bat test'
            }
        }
    }

    post {

        always {
            archiveArtifacts artifacts: 'build/reports/**/*.*', fingerprint: true
        }

        success {
            echo 'Pruebas ejecutadas correctamente'
        }

        failure {
            echo 'La ejecución presentó errores'
        }
    }
}
Autor
Dany Yesid Florez Blanco

Analista de Pruebas QA

Licencia
Proyecto desarrollado con fines de práctica en automatización de pruebas.