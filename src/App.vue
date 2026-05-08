<template>
  <div id="app">
   <nav>
  <button><router-link to="/">Check-in</router-link></button>&nbsp;&nbsp;
  <button><router-link to="/profile">My Profile</router-link></button>&nbsp;&nbsp;
  <button><router-link to="/help">Help</router-link></button>&nbsp;&nbsp;
  <button><router-link to="/settings">Settings</router-link></button>&nbsp;&nbsp;
</nav>
    
    <div class="container mt-4">
      <router-view />
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      settings: {
        theme: 'light',
        animations: true,
        sessionTimeout: 30
      },
      timeoutId: null
    }
  },
  mounted() {
    this.loadGlobalSettings()
    this.applyTheme()
    this.applyAnimations()
    this.setupSessionTimeout()
    this.setupActivityListeners()
    
    // Listen for settings changes from Settings page
    window.addEventListener('settings-changed', this.handleSettingsChange)
  },
  beforeDestroy() {
    if (this.timeoutId) clearTimeout(this.timeoutId)
    this.removeActivityListeners()
    window.removeEventListener('settings-changed', this.handleSettingsChange)
  },
  methods: {
    loadGlobalSettings() {
      const savedSettings = localStorage.getItem('patientCheckInSettings')
      if (savedSettings) {
        const parsed = JSON.parse(savedSettings)
        this.settings.theme = parsed.theme || 'light'
        this.settings.animations = parsed.animations !== undefined ? parsed.animations : true
        this.settings.sessionTimeout = parsed.sessionTimeout || 30
      }
    },
    
    handleSettingsChange(event) {
      this.settings = { ...this.settings, ...event.detail }
      this.applyTheme()
      this.applyAnimations()
      this.setupSessionTimeout()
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
        if (window.matchMedia('(prefers-color-scheme: dark)').matches) {
          document.body.classList.add('dark-theme')
        } else {
          document.body.classList.add('light-theme')
        }
      }
    },
    
    applyAnimations() {
      if (!this.settings.animations) {
        document.body.classList.add('no-animations')
      } else {
        document.body.classList.remove('no-animations')
      }
    },
    
    setupSessionTimeout() {
      if (this.timeoutId) clearTimeout(this.timeoutId)
      
      if (this.settings.sessionTimeout > 0) {
        this.timeoutId = setTimeout(() => {
          const msg = document.createElement('div')
          msg.textContent = 'Session expired due to inactivity'
          msg.style.cssText = 'position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#ef4444;color:white;padding:12px 24px;border-radius:8px;z-index:9999;'
          document.body.appendChild(msg)
          setTimeout(() => msg.remove(), 3000)
        }, this.settings.sessionTimeout * 60 * 1000)
      }
    },
    
    resetSessionTimeout() {
      if (this.settings.sessionTimeout > 0) {
        this.setupSessionTimeout()
      }
    },
    
    setupActivityListeners() {
      const events = ['click', 'keypress', 'mousemove', 'scroll', 'touchstart']
      events.forEach(event => {
        window.addEventListener(event, this.resetSessionTimeout)
      })
    },
    
    removeActivityListeners() {
      const events = ['click', 'keypress', 'mousemove', 'scroll', 'touchstart']
      events.forEach(event => {
        window.removeEventListener(event, this.resetSessionTimeout)
      })
    }
  }
}
</script>

<style>
/* Your existing styles - kept exactly as is */
/* Make the header a flex container */
.header-wrapper, 
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Push the nav links to the right */
.nav-links, 
.navbar-nav {
  margin-left: auto;
  display: flex;
  gap: 1rem;
}

#app {
  min-height: 100vh;
  background-color: #f8f9fa;
}

/* ADD THESE NEW GLOBAL STYLES FOR SETTINGS - will apply to EVERY page */

/* Dark Theme - applies to all pages */
body.dark-theme {
  background-color: #1a1a2e;
  color: #eeeeee;
}

body.dark-theme #app {
  background-color: #1a1a2e;
}

body.dark-theme nav {
  background: linear-gradient(98deg, #0f3460 0%, #0a1a2e 100%);
}

body.dark-theme button {
  background-color: #0f3460;
  border-color: #1a1a2e;
}

body.dark-theme button a {
  color: #eeeeee;
}

body.dark-theme button:hover {
  background-color: #1a4a7a;
}

body.dark-theme .card,
body.dark-theme .card-body {
  background-color: #16213e;
  border-color: #0f3460;
  color: #eeeeee;
}

body.dark-theme input,
body.dark-theme select,
body.dark-theme textarea {
  background-color: #0f3460;
  border-color: #1a1a2e;
  color: #eeeeee;
}

body.dark-theme input::placeholder,
body.dark-theme textarea::placeholder {
  color: #aaaaaa;
}

body.dark-theme .form-label,
body.dark-theme label {
  color: #dddddd;
}

body.dark-theme .table {
  color: #eeeeee;
}

body.dark-theme .modal-content {
  background-color: #16213e;
  color: #eeeeee;
}

/* Light Theme */
body.light-theme {
  background-color: #f3f4f6;
  color: #1f2937;
}

body.light-theme #app {
  background-color: #f3f4f6;
}

/* No Animations - disables all transitions globally */
body.no-animations * {
  animation: none !important;
  transition: none !important;
}

/* Smooth theme transition */
body, 
body * {
  transition: background-color 0.3s ease, color 0.3s ease, border-color 0.3s ease;
}

body.no-animations,
body.no-animations * {
  transition: none !important;
}
</style>