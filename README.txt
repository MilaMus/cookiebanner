Consent Manager Installation Instructions

1. Extract the contents of this zip file
2. Place the files in your website directory
3. Add the following code to your HTML page, inside the <head> tag:

<link rel="stylesheet" id="silktide-consent-manager-css" href="path-to-css/silktide-consent-manager.css">
<script src="path-to-js/silktide-consent-manager.js"></script>
<script>
silktideCookieBannerManager.updateCookieBannerConfig({
  background: {
    showBackground: true
  },
  cookieIcon: {
    position: "bottomRight"
  },
  cookieTypes: [
    {
      id: "n_cessaires",
      name: "Nécessaires",
      description: "<p>Ce site a besoin de quelques cookies pour rester accordé. ♪&nbsp; Vous pouvez accepter, refuser ou choisir vos préférences.</p>",
      required: false,
      onAccept: function() {
        console.log('Add accept logic for Nécessaires');
      },
      onReject: function() {
        console.log('Add reject logic for Nécessaires');
      }
    },
    {
      id: "analytics",
      name: "Analytics",
      description: "<p>These cookies help us improve the site by tracking which pages are most popular and how visitors move around the site.</p>",
      required: false,
      onAccept: function() {
        gtag('consent', 'update', {
          analytics_storage: 'granted',
        });
        dataLayer.push({
          'event': 'consent_accepted_analytics',
        });
      },
      onReject: function() {
        gtag('consent', 'update', {
          analytics_storage: 'denied',
        });
      }
    },
    {
      id: "advertising",
      name: "Advertising",
      description: "<p>These cookies provide extra features and personalization to improve your experience. They may be set by us or by partners whose services we use.</p>",
      required: false,
      onAccept: function() {
        gtag('consent', 'update', {
          ad_storage: 'granted',
          ad_user_data: 'granted',
          ad_personalization: 'granted',
        });
        dataLayer.push({
          'event': 'consent_accepted_advertising',
        });
      },
      onReject: function() {
        gtag('consent', 'update', {
          ad_storage: 'denied',
          ad_user_data: 'denied',
          ad_personalization: 'denied',
        });
      }
    }
  ],
  text: {
    banner: {
      description: "<p>Ce site a besoin de quelques cookies pour rester accordé. ♪&nbsp; Vous pouvez accepter, refuser ou choisir vos préférences<span style=\"font-size: 1rem; letter-spacing: 0.02rem;\">. </span><a href=\"https://milamus.com/mentions-legales-et-politique-de-confidentialite\" target=\"_blank\" style=\"font-size: 1rem; font-weight: normal; letter-spacing: 0.02rem; font-family: sans-serif; background-color: rgb(255, 255, 255);\">Politique des cookies.</a></p>",
      acceptAllButtonText: "Tout accepter",
      acceptAllButtonAccessibleLabel: "Accepter tous les cookies",
      rejectNonEssentialButtonText: "Tout refuser",
      rejectNonEssentialButtonAccessibleLabel: "Refuser tous les cookies non essentiels",
      preferencesButtonText: "Préférences",
      preferencesButtonAccessibleLabel: "Ouvrir les préférences de cookies"
    },
    preferences: {
      title: "Personnaliser vos préférences de cookies",
      description: "<p>Nous respectons votre vie privée. Vous pouvez choisir d’accepter ou de refuser certains types de cookies. Vos préférences seront appliquées sur l’ensemble du site.</p>",
      creditLinkText: "Propulsé par Silktide",
      creditLinkAccessibleLabel: "Lien vers Silktide"
    }
  },
  position: {
    banner: "bottomCenter"
  }
});
</script>
