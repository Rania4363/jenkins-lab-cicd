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
    // STAGES : build -> lint -> test -> matrix -> deploy
    // ============================================================
    stages {
        stage('Build') {
            steps {
                echo 'Compilation du code Python...'
                sh 'python3 -m compileall app.py'
                echo "Build = ${env.BUILD_NUMBER}"
                echo "Branche = ${env.BRANCH_NAME ?: env.GIT_BRANCH}"
                echo "Commit = ${env.GIT_COMMIT?.take(8) ?: 'inconnu'}"
                echo 'Build terminé.'
            }
        }

        stage('Lint') {
            steps {
                echo 'Vérification du style avec flake8...'
                sh 'python3 -m venv .venv'
                sh '.venv/bin/pip install flake8'
                sh '.venv/bin/flake8 app.py test_app.py --max-line-length=100'
            }
        }

        stage('Test') {
            steps {
                sh 'python3 -m venv .venv'
                sh '.venv/bin/pip install -r requirements.txt --cache-dir $PIP_CACHE_DIR'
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

        // Équivalent de parallel:matrix de GitLab
        stage('Test Matrix') {
            parallel {
                stage('Python 3.10') {
                    agent {
                        docker {
                            image 'python:3.10'
                            reuseNode true
                        }
                    }
                    steps {
                        sh 'python -m venv .venv-py310'
                        sh '.venv-py310/bin/pip install -r requirements.txt'
                        sh '.venv-py310/bin/pytest test_app.py -q'
                    }
                }
                stage('Python 3.11') {
                    agent {
                        docker {
                            image 'python:3.11'
                            reuseNode true
                        }
                    }
                    steps {
                        sh 'python -m venv .venv-py311'
                        sh '.venv-py311/bin/pip install -r requirements.txt'
                        sh '.venv-py311/bin/pytest test_app.py -q'
                    }
                }
                stage('Python 3.12') {
                    agent {
                        docker {
                            image 'python:3.12'
                            reuseNode true
                        }
                    }
                    steps {
                        sh 'python -m venv .venv-py312'
                        sh '.venv-py312/bin/pip install -r requirements.txt'
                        sh '.venv-py312/bin/pytest test_app.py -q'
                    }
                }
            }
        }

        // Équivalent du runner self-hosted de GitLab
        stage('Runner-job') {
            agent { label 'ubuntu' }
            steps {
                echo "Cette tâche s'exécute sur le runner self-hosted"
                echo "Noeud = ${env.NODE_NAME}"
            }
        }

        stage('Deploy') {
            when {
                anyOf {
                    branch 'main'
                    changeRequest()
                }
            }
            steps {
                input message: 'Déployer en production ?', ok: 'Déployer'
                echo "Déploiement depuis la branche ${env.BRANCH_NAME ?: env.GIT_BRANCH}..."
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
