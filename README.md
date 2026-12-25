# \# Event Creator

# 

# O platformă în care creezi și conduci o competiție muzicală: alegi probele, îți încarci piesele, iar echipele răspund de pe telefon. Punctajul se calculează în timp real.

# 

# Lucrare de licență: „Platformă web pentru crearea, organizarea și desfășurarea interactivă a evenimentelor, cu asistență bazată pe inteligență artificială”. Automatică și Informatică Aplicată, UTCN, 2027.

# 

# > Stadiu: în lucru, etapa 0 (fundația).

# 

# \## Problema

# 

# La un concurs muzical între prieteni, răspunsurile vin pe WhatsApp și o singură persoană adună punctele. Cu 8 echipe și 25 de piese, asta înseamnă 200 de mesaje într-o seară. Aplicația adună răspunsurile, propune punctele și ține clasamentul.

# 

# \## Ce va face prima versiune

# 

# \- Organizatorul creează un eveniment din tipuri de probe gata făcute

# \- Echipele intră cu un cod QR, fără cont

# \- Două probe: „Ghicește titlul” și „Imagine”

# \- Organizatorul controlează jocul și corectează punctele

# \- Un ecran mare arată întrebările, timpul și clasamentul live

# 

# După prima versiune urmează un asistent AI pentru organizator.

# 

# \## Tehnologii

# 

# | Parte | Tehnologie | Rol |

# | --- | --- | --- |

# | Backend | Java 25, Spring Boot | Logica jocului și API-ul |

# | Bază de date | PostgreSQL | Conturi, evenimente, răspunsuri |

# | Frontend | React | Editorul, panoul organizatorului, ecranul mare, telefonul |

# | Timp real | WebSocket | Răspunsuri și clasament live |

# 

# \## Structura proiectului

# 

# ```

# backend/    serverul, organizat pe funcționalități

# frontend/   site-ul

# docs/       cerințe, decizii, diagrame, harta codului

# ```

# 

# \## Cum pornești proiectul

# 

# Se completează în etapa 0, când pornesc backend-ul și frontend-ul.

# 

# \## Cum lucrez

# 

# Fiecare funcție pornește de la un issue, se scrie pe un branch separat și intră în `main` printr-un pull request.

# 

# \## Autor

# 

# Bonatiu Alexandru, \[github.com/BonatiuAlexandru](https://github.com/BonatiuAlexandru)

