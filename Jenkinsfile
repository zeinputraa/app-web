pipeline {
    agent any

    environment {
        IMAGE_NAME = 'zeinputraa/app-web'
        CONTAINER_NAME = 'app-web_expo'
    }

    stages {
        stage('Checkout') {
            steps {
                echo '📦 Checkout code...'
                checkout scm
            }
        }

        stage('Cleanup') {
            steps {
                echo '🧹 Cleanup...'
                sh '''
                    # Stop containers
                    docker compose down || true
                    docker rm -f ${CONTAINER_NAME} || true
                    
                    # Prune untuk clear cache
                    docker system prune -f
                    docker builder prune -f
                '''
            }
        }

        stage('Build & Deploy') {
            steps {
                echo '🚀 Build dan Deploy dengan Docker Compose...'
                sh '''
                    # Install dependencies first
                    npm install --legacy-peer-deps
                    
                    # Build dengan retry mechanism
                    MAX_RETRIES=3
                    RETRY_COUNT=0
                    
                    while [ $RETRY_COUNT -lt $MAX_RETRIES ]; do
                        echo "Attempt $((RETRY_COUNT + 1)) of $MAX_RETRIES"
                        
                        if docker compose up -d --build; then
                            echo "✅ Build successful!"
                            break
                        else
                            RETRY_COUNT=$((RETRY_COUNT + 1))
                            if [ $RETRY_COUNT -lt $MAX_RETRIES ]; then
                                echo "⚠️ Build failed, cleaning and retrying..."
                                docker compose down
                                docker system prune -f
                                # Clear npm cache juga
                                npm cache clean --force
                                sleep 5
                            else
                                echo "❌ Build failed after $MAX_RETRIES attempts"
                                exit 1
                            fi
                        fi
                    done
                    
                    # Tunggu container siap
                    sleep 10
                    
                    # Check status
                    docker ps | grep ${CONTAINER_NAME}
                '''
            }
        }

        stage('Verify') {
            steps {
                echo '✅ Verifikasi deployment...'
                sh '''
                    echo "Container Status:"
                    docker ps | grep ${CONTAINER_NAME}
                    
                    echo ""
                    echo "Container Logs:"
                    docker logs --tail 20 ${CONTAINER_NAME}
                '''
            }
        }
    }

    post {
        success {
            echo '''
╔═══════════════════════════════════════════════════════╗
║              ✅ DEPLOYMENT BERHASIL! ✅               ║
╠═══════════════════════════════════════════════════════╣
║                                                       ║
║  🌐 Akses Aplikasi:                                  ║
║     • Metro Bundler: http://localhost:8081           ║
║     • Expo App:     http://localhost:19000          ║
║     • Web Browser:  http://localhost:19006          ║
║                                                       ║
║  📱 Development:                                     ║
║     • Scan QR di terminal atau localhost:19000       ║
║     • Gunakan Expo Go di Android/iOS                ║
║     • Web development di localhost:19006             ║
║                                                       ║
║  🔍 Logs:                                           ║
║     docker compose logs -f app-web_expo              ║
║                                                       ║
╚═══════════════════════════════════════════════════════╝
'''
        }
        failure {
            echo '''
╔═══════════════════════════════════════╗
║         ❌ DEPLOYMENT GAGAL ❌        ║
╠═══════════════════════════════════════╣
║                                       ║
║  Cek logs:                           ║
║  docker logs praktikum_modul3_reactnative
║                                       ║
║  Manual test:                        ║
║  docker compose up                   ║
║                                       ║
╚═══════════════════════════════════════╝
'''
        }
        always {
            echo '🏁 Pipeline selesai'
        }
    }
}