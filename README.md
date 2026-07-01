# orthnow-developer-assignment

Task 01 - GTM Event Schema

OrthoNow's website has the following key interactions: 

• Appointment booking form - 3 steps: (1) select clinic location + specialty, (2) enter 
name/phone/preferred date, (3) confirm booking 

• 'Call Now' buttons - present on homepage, each clinic location page, and the landing page 

• WhatsApp chat widget - floating button, opens wa.me link 

• 'Download Patient Guide' - PDF download, gated behind name + phone form 

• Clinic location page views - 9 pages, one per clinic 

• Blog article reads - scroll depth matters here 

Deliver the following: 

• A complete GTM event schema - every event you would implement, in a structured table. For 
each event: Event Name, Trigger Type, Key Parameters (minimum 3 per event), and which 
GA4 report or audience this event feeds into. 

Task 02 - Landing Page Build 

OrthoNow's current 'Book a Consultation' landing page converts at 2.1%. Build a replacement. 

Requirements: 

• Build using HTML, CSS, and vanilla JS - no frameworks. It must be a single self-contained file 
that runs in a browser without a server. 

• The page is for the campaign: 'Get an expert orthopaedic opinion - Book your consultation at 
OrthoNow.' Target audience: working professionals aged 28–50 in Bengaluru experiencing 
knee or back pain. 

• Must include: headline + subheadline, a 2-field form (Name + Phone - keep it minimal), a trust 
element (you decide what - reviews, doctor credentials, clinic count), a primary CTA button, 
and mobile responsiveness. 

• The form submit should: (a) fire a GTM dataLayer push - window.dataLayer.push({event: 
'consultation_form_submitted', ...}) with at least 2 parameters, (b) show a thank-you state 
without page reload. 

• Core Web Vitals: the page must score 90+ on PageSpeed Insights Mobile. Submit your 
PageSpeed screenshot.

• For the 3-step booking form specifically: define exactly how you would track funnel drop-off 
between steps. What GTM trigger fires at each step, what dataLayer push looks like, and how 
you would surface the step-level drop-off in GA4 Funnel Exploration.

Task 03 - Integration Design 

This is a written task - no code required. 

OrthoNow wants to connect their new landing page to their CRM setup. They use HubSpot as their 
CRM. When a patient submits the consultation form, three things need to happen automatically:

• A new contact is created (or updated if the phone number already exists) in HubSpot with: 
Name, Phone, Clinic Preference (from the form), Source = 'Google Ads - Consultation Landing 
Page', and Lead Status = 'New Enquiry' 

• A WhatsApp message is sent to the patient within 2 minutes confirming their enquiry (via 
Namoza's WhatsApp Business API setup on Karix) 

• The Google Ads conversion 'consultation_form_submitted' fires so the campaign can optimise 
toward this action 

Answer the following in 300–400 words: 

• How would you architect this integration end-to-end? What connects to what, in what order, 
and what technology sits at each step? Be specific - name the actual tools/methods (HubSpot 
Forms API vs. native embed vs. Zapier vs. Make vs. direct API call - pick one and justify it). 

• What is the single biggest failure point in this setup, and how would you build a fallback for it? 

• The WhatsApp message must fire within 2 minutes. What could break this SLA and how 
would you monitor it?

• One conversion action you would import into Google Ads from this schema, and why that one 
over the others. 
