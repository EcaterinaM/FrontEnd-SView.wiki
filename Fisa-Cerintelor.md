# Secretar View(Front End)

## 1.Descriere
Aplicaţia are că scop să reducă timpul de aşteptare al studenţilor pentru a primi un document şi de asemenea ajută şi  pe partea administrative că acest proces  să fie făcut mai logic şi rapid. Utilizatorul(secretara) va avea la dispoziţie să vadă lista cu cererile pe care le-a primit şi conform unor criterii această va acceptă sau nu să îi ofere acest document studentului.Această poate folosi aplicaţia doar prin logare utilizând contul de webmail.  La nivelul aplicaţiei cererile pot fi  : adeverinţe de transport, cereri pentru susţinerea examenului de restanţă, respectiv mărire, bursă şi de asemenea, transfer.

## 2.Domeniu
Vor fi prezentate anumite scenarii de utilizare în care utilizatorul (secretara) va putea gestiona o aplicaţie prin intermediul căreia, utilizând un cont şi o parolă, reuşeşte să răspundă în timp util cererilor adresate de către student.

## 3.Actori/interese
### 3.1.Facultatea
 Pune la dispoziţia utilizatorului un sistem online ce le oferă posibilitatea de a răspunde numărului mare de cereri (în legătură cu diferite documente) adresate de către studenţi într-un timp cât mai eficient.
Utilizatorul (secretara): dispune de posibilitatea accesării unei astfel de aplicaţii, precum şi de o modalitate mult mai utilia de a gestiona cererile primite.
### 3.2.Studenţii
 Au oportunitatea de a-şi completă formularele / cererile şi de a primi un răspuns online, în cel mai scurt timp.

## 4.Actori si obiective
Utilizatorul (secretara): se loghează în aplicaţie prin intermediul contului propriu(webmail) , accesează aplicaţia şi va putea vizualiza lista cu cererile de adeverinţe ale studenţilor din facultate (sau alte documente).

## 5.Scenarii de utilizare
 ### 5.1 Utilizatorul se logheaza
   ### 5.1.1 Obiectiv / context

       Secretara încearcă să se logheze în contul personal. 
   ### 5.1.2 Scenariu / pasi
   Această acţiune poate avea una din următoarele consecinţe

	Accesarea aplicaţiei, în cazul unui login reuşit
	Re-initializarea procesului de login, în cazul unui login nereuşit (user sau parolă introduse greşit)
 ### 5.2 Utilizatorul selecteaza cererea

   ### 5.2.1 Obiectiv / context

       Funcţionalitatea principala a aplicaţiei este cea de a procesa anumite cereri către secretariat.
       Utilizatorului i se prezintă o lista cu anumite tipuri de cereri.

   ### 5.2.2 Scenariu / pasi
       
       Odata logata in aplicatie, secretara poate accesa cererile active, verificand statusul studentilor folosindu-se de 
       history-urile acestora pentru a confirma/respinge cererea.
      1.Cerere de transport: dacă acesta este la buget, va confirmă cererea, respectiv dacă acesta este la taxa, o va 
      respinge
      2.Cerere de susţinere a unui examen restant: dacă acesta a plătit susţinerea examenului, va confirmă cererea, 
      3.respectiv dacă nu a achitat, cererea va fi respinsă; 
      4.Cerere de bursă 
      5.Cerere de susţinere a unei măriri 
      6.Cerere de transfer 
## 5.3 Notificare

   ### 5.3.1 Obiectiv / context
     La finalizarea analizei fiecărei cereri, secretara va transmite o notificare, anunţându-l astfel dacă cererea i-a 
     fost acceptată sau nu.

   ### 5.3.2 Scenariu / pasi
        Secretara verifică dacă studentul se încadrează în standardele respective cererii lui
	Studentului îi este trimis un răspuns, fie prin SMS sau email, prin care este anunţat dacă cererea lui a fost 
        acceptată sau nu










