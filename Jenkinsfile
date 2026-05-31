pipeline {
    // Ejecuta el pipeline en cualquier agente (servidor) disponible en Jenkins
    agent any

    stages {
        // Etapa 1: Build (Compilar el código fuente)
        stage('Build') {
            steps {
                echo 'Iniciando la compilación del código fuente...'
                sh 'docker build -t mi-app .' (para Docker)
            }
        }

        // Test (Ejecutar pruebas unitarias)
        stage('Test') {
            steps {
                echo 'Ejecutando pruebas unitarias...'
                sh 'npm test' 
            }
        }

        // Deploy (Desplegar en entorno de prueba)
        stage('Deploy') {
            steps {
                echo 'Desplegando la aplicación en el entorno de prueba...'
                sh 'docker run -d -p 8080:80 mi-app'
            }
        }
    }
}
