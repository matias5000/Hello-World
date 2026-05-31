pipeline {
    // Ejecuta el pipeline en cualquier agente (servidor) disponible en Jenkins
    agent any

    stages {
        // Etapa 1: Build (Compilar el código fuente)
        stage('Build') {
            steps {
                echo 'Iniciando la compilación del código fuente...'
                // Reemplaza esto con tu comando real de compilación. Ejemplos:
                // sh 'npm install' (para Node.js)
                // sh 'mvn clean package' (para Java/Maven)
                // sh 'docker build -t mi-app .' (para Docker)
            }
        }

        // Etapa 2: Test (Ejecutar pruebas unitarias)
        stage('Test') {
            steps {
                echo 'Ejecutando pruebas unitarias...'
                // Reemplaza esto con tu comando real de pruebas. Ejemplos:
                // sh 'npm test' 
                // sh 'mvn test'
                // sh 'pytest'
            }
        }

        // Etapa 3: Deploy (Desplegar en entorno de prueba)
        stage('Deploy') {
            steps {
                echo 'Desplegando la aplicación en el entorno de prueba...'
                // Reemplaza esto con tu comando real de despliegue. Ejemplos:
                // sh './scripts/deploy-qa.sh'
                // sh 'docker run -d -p 8080:80 mi-app'
            }
        }
    }
}
