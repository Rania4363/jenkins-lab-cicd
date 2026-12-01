pipeline {
    agent any

    // ============================================================
    // VARIABLES D'ENVIRONNEMENT (équivalent au bloc variables)
    // ============================================================
    environment {
        PIP_CACHE_DIR = "${WORKSPACE}/.cache/pip"
    }

    // ============================================================
    // OPTIONS : conserve les builds, timeout
    // ============================================================
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 15, unit: 'MINUTES')
    }

    // ============================================================
    // STAGES : build -> lint -> test -> deploy
    // ============================================================
    stages {
        stage('Build') {
            steps {
                echo 'Compilation du code Python...'
                sh 'python3 -m compileall app.py'
                echo "Build = ${env.BUILD_NUMBER}"
                echo "Branche = ${env.GIT_BRANCH ?: 'inconnue'}"
                echo "Commit = ${env.GIT_COMMIT?.take(8) ?: 'inconnu'}"
                echo 'Build terminé.'
            }
        }

        stage('Lint') {
            steps {
                echo 'Vérification du style avec flake8...'

                // 1. Créer l'environnement virtuel
                sh 'python3 -m venv .venv'

                // 2. Installer flake8
                sh '.venv/bin/pip install flake8'

                // 3. Utiliser le flake8 du venv
                sh '.venv/bin/flake8 app.py test_app.py --max-line-length=100'
            }
        }

        stage('Test') {
            steps {
                // 1. Créer l'environnement virtuel
                sh 'python3 -m venv .venv'

                // 2. Installer les dépendances DANS le venv
                sh '.venv/bin/pip install -r requirements.txt --cache-dir $PIP_CACHE_DIR'

                // 3. Exécution des tests avec pytest
                echo 'Exécution des tests avec pytest…'
                sh '.venv/bin/pytest test_app.py -v --junitxml=report.xml --cov=app --cov-report=term'
            }
            post {
                always {
                    junit 'report.xml'
                    archiveArtifacts artifacts: 'report.xml, .coverage', fingerprint: true
                }
            }
        }

        stage('Deploy') {
            steps {
                echo "Déploiement depuis la branche ${env.GIT_BRANCH ?: 'inconnue'}..."
                echo 'Déploiement simulé terminé.'
            }
        }
    }

    // ============================================================
    // POST : actions finales
    // ============================================================
    post {
        success {
            echo 'Pipeline terminée avec succès !'
        }
        failure {
            echo 'La pipeline a échoué.'
        }
        always {
            cleanWs()
        }
    }
}
