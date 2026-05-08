<template>
  <div class="settings-page">
    <div class="container">
      <div class="settings-header">
        <h1 class="page-title">Settings</h1>
        <p class="page-description">Configure your patient check-in system preferences</p>
      </div>

      <div class="settings-grid">
        <!-- Appearance Settings -->
        <div class="card">
          <div class="card-header">
            <h3>Appearance</h3>
          </div>
          <div class="card-body">
            <div class="form-group">
              <label class="form-label">Theme</label>
              <select class="form-select" v-model="settings.theme" @change="applyTheme">
                <option value="light">Light</option>
                <option value="dark">Dark</option>
                <option value="auto">Auto</option>
              </select>
            </div>
            
            <div class="form-group">
              <label class="form-label">Language</label>
              <select class="form-select" v-model="settings.language" @change="applyLanguage">
                <option value="en">English</option>
                <option value="es">Español</option>
                <option value="fr">Français</option>
                <option value="de">Deutsch</option>
              </select>
            </div>

            <div class="form-group">
              <label class="form-label">
                <input type="checkbox" v-model="settings.animations" @change="applyAnimations" />
                Enable Animations
              </label>
            </div>
          </div>
        </div>

        <!-- Notification Settings -->
        <div class="card">
          <div class="card-header">
            <h3>Notifications</h3>
          </div>
          <div class="card-body">
            <div class="form-group">
              <label class="form-label">
                <input type="checkbox" v-model="settings.soundEnabled" />
                Enable Sound Notifications
              </label>
            </div>
            
            <div class="form-group">
              <label class="form-label">
                <input type="checkbox" v-model="settings.desktopNotifications" @change="handleDesktopNotifications" />
                Enable Desktop Notifications
              </label>
            </div>

            <div class="form-group">
              <label class="form-label">
                <input type="checkbox" v-model="settings.emailNotifications" />
                Email Notifications
              </label>
            </div>
          </div>
        </div>

        <!-- System Settings -->
        <div class="card">
          <div class="card-header">
            <h3>System</h3>
          </div>
          <div class="card-body">
            <div class="form-group">
              <label class="form-label">Default Queue Limit</label>
              <input 
                type="number" 
                class="form-input" 
                v-model.number="settings.queueLimit"
                min="10"
                max="200"
              />
            </div>
            
            <div class="form-group">
              <label class="form-label">Session Timeout (minutes)</label>
              <input 
                type="number" 
                class="form-input" 
                v-model.number="settings.sessionTimeout"
                min="5"
                max="120"
                @change="setupSessionTimeout"
              />
            </div>

            <div class="form-group">
              <label class="form-label">
                <input type="checkbox" v-model="settings.autoSave" />
                Auto-save Form Data
              </label>
            </div>
          </div>
        </div>

        <!-- Privacy Settings -->
        <div class="card">
          <div class="card-header">
            <h3>Privacy</h3>
          </div>
          <div class="card-body">
            <div class="form-group">
              <label class="form-label">
                <input type="checkbox" v-model="settings.dataCollection" />
                Allow Anonymous Usage Data Collection
              </label>
            </div>
            
            <div class="form-group">
              <label class="form-label">
                <input type="checkbox" v-model="settings.cookiesEnabled" />
                Enable Cookies
              </label>
            </div>

            <div class="form-group">
              <label class="form-label">
                <input type="checkbox" v-model="settings.analyticsEnabled" />
                Enable Analytics
              </label>
            </div>
          </div>
        </div>
      </div>

      <!-- Action Buttons -->
      <div class="settings-actions">
        <button class="btn btn-primary" @click="saveSettings">
          Save Settings
        </button>
        <button class="btn btn-secondary" @click="resetSettings">
          Reset to Default
        </button>
        <button class="btn btn-outline" @click="exportSettings">
          Export Settings
        </button>
      </div>

      <!-- Status Message -->
      <div v-if="statusMessage" class="status-message" :class="statusType">
        {{ statusMessage }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Settings',
  data() {
    return {
      settings: {
        theme: 'light',
        language: 'en',
        animations: true,
        soundEnabled: true,
        desktopNotifications: false,
        emailNotifications: false,
        queueLimit: 50,
        sessionTimeout: 30,
        autoSave: true,
        dataCollection: false,
        cookiesEnabled: true,
        analyticsEnabled: false
      },
      statusMessage: '',
      statusType: 'success',
      timeoutId: null
    }
  },
  mounted() {
    this.loadSettings()
    this.applyTheme()
    this.applyLanguage()
    this.applyAnimations()
    this.setupSessionTimeout()
    
    // Reset timeout on user activity
    const events = ['click', 'keypress', 'mousemove', 'scroll', 'touchstart']
    events.forEach(event => {
      window.addEventListener(event, () => this.resetSessionTimeout())
    })
  },
  beforeDestroy() {
    // Clean up timeout when component is destroyed
    if (this.timeoutId) {
      clearTimeout(this.timeoutId)
    }
    
    // Remove event listeners
    const events = ['click', 'keypress', 'mousemove', 'scroll', 'touchstart']
    events.forEach(event => {
      window.removeEventListener(event, () => this.resetSessionTimeout())
    })
  },
  methods: {
    loadSettings() {
      const savedSettings = localStorage.getItem('patientCheckInSettings')
      if (savedSettings) {
        this.settings = { ...this.settings, ...JSON.parse(savedSettings) }
      }
    },
    
    saveSettings() {
      localStorage.setItem('patientCheckInSettings', JSON.stringify(this.settings))
      this.applyTheme()
      this.applyLanguage()
      this.applyAnimations()
      this.setupSessionTimeout()
      this.showStatus('Settings saved successfully!', 'success')
    },
    
    resetSettings() {
      this.settings = {
        theme: 'light',
        language: 'en',
        animations: true,
        soundEnabled: true,
        desktopNotifications: false,
        emailNotifications: false,
        queueLimit: 50,
        sessionTimeout: 30,
        autoSave: true,
        dataCollection: false,
        cookiesEnabled: true,
        analyticsEnabled: false
      }
      this.applyTheme()
      this.applyLanguage()
      this.applyAnimations()
      this.setupSessionTimeout()
      this.showStatus('Settings reset to default', 'info')
    },
    
    exportSettings() {
      const dataStr = JSON.stringify(this.settings, null, 2)
      const dataUri = 'data:application/json;charset=utf-8,'+ encodeURIComponent(dataStr)
      const exportFileDefaultName = 'patient-check-in-settings.json'
      
      const linkElement = document.createElement('a')
      linkElement.setAttribute('href', dataUri)
      linkElement.setAttribute('download', exportFileDefaultName)
      linkElement.click()
      
      this.showStatus('Settings exported successfully!', 'success')
    },
    
    applyTheme() {
      // Remove existing theme classes
      document.body.classList.remove('light-theme', 'dark-theme')
      
      // Apply selected theme
      if (this.settings.theme === 'dark') {
        document.body.classList.add('dark-theme')
      } else if (this.settings.theme === 'light') {
        document.body.classList.add('light-theme')
      } else if (this.settings.theme === 'auto') {
        // Check system preference
        if (window.matchMedia('(prefers-color-scheme: dark)').matches) {
          document.body.classList.add('dark-theme')
        } else {
          document.body.classList.add('light-theme')
        }
      }
      
      // Save preference
      localStorage.setItem('appTheme', this.settings.theme)
    },
    
    applyLanguage() {
      // Store language preference
      localStorage.setItem('appLanguage', this.settings.language)
      // Emit event for other components to react
      window.dispatchEvent(new CustomEvent('language-changed', { 
        detail: { language: this.settings.language } 
      }))
    },
    
    applyAnimations() {
      if (!this.settings.animations) {
        document.body.classList.add('no-animations')
      } else {
        document.body.classList.remove('no-animations')
      }
    },
    
    async handleDesktopNotifications() {
      if (this.settings.desktopNotifications) {
        await this.requestNotificationPermission()
      }
    },
    
    async requestNotificationPermission() {
      if (!('Notification' in window)) {
        this.settings.desktopNotifications = false
        this.showStatus('This browser does not support desktop notifications', 'error')
        return
      }
      
      if (Notification.permission === 'granted') {
        this.showStatus('Notifications already enabled', 'success')
        // Test notification
        new Notification('Notifications enabled', { 
          body: 'You will receive notifications from the clinic system',
          icon: '/favicon.ico'
        })
      } else if (Notification.permission !== 'denied') {
        const permission = await Notification.requestPermission()
        if (permission !== 'granted') {
          this.settings.desktopNotifications = false
          this.showStatus('Notification permission denied', 'error')
        } else {
          this.showStatus('Notifications enabled successfully!', 'success')
        }
      } else {
        this.settings.desktopNotifications = false
        this.showStatus('Notification permission blocked. Please enable in browser settings.', 'error')
      }
    },
    
    setupSessionTimeout() {
      // Clear existing timeout
      if (this.timeoutId) {
        clearTimeout(this.timeoutId)
      }
      
      // Set new timeout if session timeout > 0
      if (this.settings.sessionTimeout > 0) {
        this.timeoutId = setTimeout(() => {
          this.showStatus('Session expired due to inactivity', 'info')
          // You can add redirect to login or clear sensitive data here
          this.$emit('session-expired')
        }, this.settings.sessionTimeout * 60 * 1000)
      }
    },
    
    resetSessionTimeout() {
      if (this.settings.sessionTimeout > 0) {
        this.setupSessionTimeout()
      }
    },
    
    showStatus(message, type) {
      this.statusMessage = message
      this.statusType = type
      setTimeout(() => {
        this.statusMessage = ''
      }, 3000)
    }
  }
}
</script>

<style scoped>
.settings-page {
  padding: 2rem 0;
  min-height: 100vh;
}

.settings-header {
  text-align: center;
  margin-bottom: 3rem;
}

.page-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #3b82f6;
  margin-bottom: 0.5rem;
}

.page-description {
  color: #6b7280;
  font-size: 1.1rem;
}

.settings-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.card {
  background-color: white;
  border-radius: 1rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  transition: transform 200ms ease, box-shadow 200ms ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
}

.card-header {
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid #e5e7eb;
  background-color: #f9fafb;
}

.card-header h3 {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 600;
  color: #374151;
}

.card-body {
  padding: 1.5rem;
}

.form-group {
  margin-bottom: 1.25rem;
}

.form-group:last-child {
  margin-bottom: 0;
}

.form-label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #374151;
}

.form-label input[type="checkbox"] {
  margin-right: 0.5rem;
}

.form-input,
.form-select {
  width: 100%;
  padding: 0.625rem 0.875rem;
  border: 1px solid #d1d5db;
  border-radius: 0.5rem;
  background-color: white;
  transition: border-color 150ms ease, box-shadow 150ms ease;
}

.form-input:focus,
.form-select:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.settings-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
  margin-bottom: 2rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.625rem 1.25rem;
  font-weight: 500;
  border-radius: 0.5rem;
  transition: all 200ms ease;
  cursor: pointer;
  border: 1px solid transparent;
  text-decoration: none;
}

.btn-primary {
  background-color: #3b82f6;
  color: white;
}

.btn-primary:hover {
  background-color: #2563eb;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.btn-secondary {
  background-color: #6b7280;
  color: white;
}

.btn-secondary:hover {
  background-color: #4b5563;
}

.btn-outline {
  background-color: transparent;
  border-color: #3b82f6;
  color: #3b82f6;
}

.btn-outline:hover {
  background-color: #3b82f6;
  color: white;
}

.status-message {
  padding: 1rem;
  border-radius: 0.5rem;
  text-align: center;
  font-weight: 500;
  margin-top: 1rem;
  animation: slideIn 0.3s ease;
}

.status-message.success {
  background-color: #10b981;
  color: white;
}

.status-message.error {
  background-color: #ef4444;
  color: white;
}

.status-message.info {
  background-color: #3b82f6;
  color: white;
}

@keyframes slideIn {
  from {
    transform: translateY(-20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

/* Dark Theme Styles */
.dark-theme {
  background-color: #1a1a2e;
  color: #eee;
}

.dark-theme .settings-page {
  background-color: #1a1a2e;
}

.dark-theme .card {
  background-color: #16213e;
  border: 1px solid #0f3460;
}

.dark-theme .card-header {
  background-color: #0f3460;
  border-bottom-color: #1a1a2e;
}

.dark-theme .card-header h3 {
  color: #eee;
}

.dark-theme .form-input,
.dark-theme .form-select {
  background-color: #0f3460;
  border-color: #1a1a2e;
  color: #eee;
}

.dark-theme .form-input:focus,
.dark-theme .form-select:focus {
  border-color: #3b82f6;
}

.dark-theme .form-label {
  color: #ddd;
}

.dark-theme .page-description {
  color: #aaa;
}

/* Light Theme */
.light-theme {
  background-color: #f3f4f6;
  color: #1f2937;
}

/* No Animations */
.no-animations * {
  animation: none !important;
  transition: none !important;
}

@media (max-width: 768px) {
  .settings-grid {
    grid-template-columns: 1fr;
  }
  
  .settings-actions {
    flex-direction: column;
  }
  
  .btn {
    width: 100%;
  }
}
</style>