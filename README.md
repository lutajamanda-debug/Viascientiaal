<!DOCTYPE html>
<html lang="sq">
<!-- Add this inside <head> BEFORE </head> -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
    :root {
        --primary-color: #0f172a;
        --secondary-color: #2563eb;
        --accent-color: #60a5fa;
        --light-blue: #dbeafe;
        --text-color: #1e293b;
        --bg-color: #f8fafc;
        --white: #ffffff;
        --glass: rgba(255,255,255,0.1);
    }

    *{
        box-sizing:border-box;
    }

    body {
        font-family: 'Poppins', sans-serif;
        background: linear-gradient(to bottom, #f8fafc, #edf4ff);
        color: var(--text-color);
        margin: 0;
        padding: 0;
        overflow-x: hidden;
    }

    /* Animated background */
    body::before{
        content:"";
        position:fixed;
        width:500px;
        height:500px;
        background:rgba(37,99,235,0.08);
        border-radius:50%;
        top:-200px;
        right:-100px;
        z-index:-1;
        filter:blur(50px);
    }

    body::after{
        content:"";
        position:fixed;
        width:400px;
        height:400px;
        background:rgba(96,165,250,0.12);
        border-radius:50%;
        bottom:-150px;
        left:-100px;
        z-index:-1;
        filter:blur(60px);
    }

    header {
        background:
        linear-gradient(rgba(15,23,42,0.75), rgba(37,99,235,0.75)),
        url('data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD...');
        background-size: cover;
        background-position: center;
        color: white;
        padding: 5rem 1rem;
        text-align: center;
        position: relative;
    }

    .header-overlay{
        backdrop-filter: blur(3px);
        padding:20px;
        border-radius:20px;
        background:rgba(255,255,255,0.05);
        display:inline-block;
    }

    .logo {
        width: 150px;
        height: 150px;
        border-radius: 50%;
        border: 5px solid rgba(255,255,255,0.8);
        box-shadow: 0 8px 30px rgba(0,0,0,0.3);
        margin-bottom: 20px;
        object-fit: cover;
        transition: 0.4s ease;
    }

    .logo:hover{
        transform: scale(1.05) rotate(2deg);
    }

    header h1 {
        font-size: 4rem;
        margin:0;
        letter-spacing:2px;
        font-weight:700;
        text-shadow:0 4px 10px rgba(0,0,0,0.3);
    }

    header p{
        font-size:1.2rem;
        margin-top:15px;
        opacity:0.95;
    }

    nav {
        background: rgba(15,23,42,0.95);
        backdrop-filter: blur(12px);
        display:flex;
        justify-content:center;
        flex-wrap:wrap;
        position:sticky;
        top:0;
        z-index:1000;
        padding:1rem;
        box-shadow:0 4px 20px rgba(0,0,0,0.08);
    }

    nav a{
        color:white;
        text-decoration:none;
        margin:5px;
        padding:12px 18px;
        border-radius:30px;
        transition:0.3s ease;
        font-weight:500;
    }

    nav a:hover{
        background:linear-gradient(135deg,#2563eb,#60a5fa);
        transform:translateY(-2px);
    }

    .container{
        max-width:1200px;
        margin:auto;
        padding:30px 20px;
    }

    .section-card{
        background:rgba(255,255,255,0.75);
        backdrop-filter:blur(15px);
        border-radius:25px;
        padding:3rem;
        margin-bottom:2.5rem;
        box-shadow:0 10px 40px rgba(0,0,0,0.07);
        border:1px solid rgba(255,255,255,0.3);
        transition:0.4s ease;
    }

    .section-card:hover{
        transform:translateY(-5px);
    }

    .section-title{
        color:var(--primary-color);
        font-size:2.2rem;
        margin-bottom:20px;
        display:flex;
        align-items:center;
        gap:12px;
        position:relative;
    }

    .section-title::after{
        content:"";
        width:70px;
        height:4px;
        border-radius:10px;
        background:linear-gradient(to right,#2563eb,#60a5fa);
        position:absolute;
        bottom:-10px;
        left:0;
    }

    /* Albania flag */
    .flag-banner{
        margin-top:25px;
        display:flex;
        justify-content:center;
    }

    .flag-banner img{
        width:110px;
        border-radius:12px;
        box-shadow:0 5px 20px rgba(0,0,0,0.15);
    }

    /* Zoom section */
    .zoom-announcement{
        background:
        linear-gradient(135deg, rgba(37,99,235,0.95), rgba(96,165,250,0.95));
        color:white;
        padding:3rem;
        border-radius:25px;
        text-align:center;
        box-shadow:0 10px 30px rgba(37,99,235,0.25);
        position:relative;
        overflow:hidden;
    }

    .zoom-announcement::before{
        content:"";
        position:absolute;
        width:250px;
        height:250px;
        background:rgba(255,255,255,0.08);
        border-radius:50%;
        top:-80px;
        right:-50px;
    }

    /* Team */
    .team-grid,
    .projects-grid,
    .magazine-grid{
        display:grid;
        grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
        gap:25px;
        margin-top:30px;
    }

    .team-member,
    .project-item,
    .magazine-card{
        background:white;
        border-radius:20px;
        padding:25px;
        box-shadow:0 8px 20px rgba(0,0,0,0.06);
        transition:0.35s ease;
    }

    .team-member:hover,
    .project-item:hover,
    .magazine-card:hover{
        transform:translateY(-8px);
        box-shadow:0 15px 35px rgba(0,0,0,0.12);
    }

    .team-member{
        text-align:center;
        background:linear-gradient(to bottom,#ffffff,#eff6ff);
    }

    .team-member i{
        font-size:3.5rem;
        color:#2563eb;
        margin-bottom:15px;
    }

    .project-item{
        border-left:6px solid #2563eb;
    }

    .project-item h3{
        color:#0f172a;
        display:flex;
        align-items:center;
        gap:10px;
    }

    /* Magazine cards */
    .magazine-card iframe{
        width:100%;
        height:350px;
        border:none;
        border-radius:15px;
        margin-top:15px;
    }

    .magazine-card a{
        display:inline-block;
        margin-top:15px;
        background:linear-gradient(135deg,#2563eb,#60a5fa);
        color:white;
        padding:12px 20px;
        border-radius:30px;
        text-decoration:none;
        font-weight:600;
        transition:0.3s;
    }

    .magazine-card a:hover{
        transform:scale(1.05);
    }

    /* Contact */
    .contact-info div{
        margin-bottom:18px;
        padding:18px;
        border-radius:15px;
        background:#f1f5f9;
        transition:0.3s;
    }

    .contact-info div:hover{
        background:#dbeafe;
    }

    .contact-info a{
        color:#2563eb;
        text-decoration:none;
        font-weight:600;
    }

    footer{
        background:#0f172a;
        color:#cbd5e1;
        text-align:center;
        padding:3rem 1rem;
        margin-top:4rem;
    }

    footer p{
        margin:10px 0;
    }

    @media(max-width:768px){

        header h1{
            font-size:2.5rem;
        }

        .section-card{
            padding:2rem;
        }

        nav{
            flex-direction:column;
            align-items:center;
        }
    }
</style>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Via Scientia | Faqja Zyrtare</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        /* CSS Styles */
        :root {
            --primary-color: #1a365d;
            --secondary-color: #2b6cb0;
            --accent-color: #e2e8f0;
            --text-color: #2d3748;
            --bg-color: #f7fafc;
            --white: #ffffff;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--text-color);
            background-color: var(--bg-color);
            margin: 0;
            padding: 0;
            scroll-behavior: smooth;
        }

        header {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: var(--white);
            padding: 3rem 1rem;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        /* Logo Styling */
        .logo {
            width: 130px;
            height: 130px;
            border-radius: 50%;
            border: 4px solid var(--white);
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            margin-bottom: 15px;
            object-fit: cover;
            background-color: var(--white); 
        }

        header h1 {
            margin: 0;
            font-size: 3rem;
            letter-spacing: 2px;
        }

        header p {
            margin: 10px 0 0 0;
            font-size: 1.2rem;
            font-weight: 300;
        }

        nav {
            background-color: #1a202c;
            color: white;
            display: flex;
            justify-content: center;
            padding: 1rem;
            position: sticky;
            top: 0;
            z-index: 1000;
            flex-wrap: wrap;
        }

        nav a {
            color: white;
            text-decoration: none;
            padding: 0.5rem 1rem;
            margin: 0 5px;
            border-radius: 4px;
            transition: background 0.3s;
            font-weight: 500;
        }

        nav a:hover {
            background-color: var(--secondary-color);
        }

        .container {
            max-width: 1100px;
            margin: 2rem auto;
            padding: 0 20px;
        }

        .section-card {
            background: var(--white);
            padding: 2.5rem;
            margin-bottom: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border-top: 4px solid var(--secondary-color);
        }

        .section-title {
            color: var(--primary-color);
            font-size: 2rem;
            margin-top: 0;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        /* Ekipi Styling */
        .team-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .team-member {
            background: var(--accent-color);
            padding: 20px;
            border-radius: 8px;
            text-align: center;
        }

        .team-member i {
            font-size: 3rem;
            color: var(--primary-color);
            margin-bottom: 15px;
        }

        /* Projektet Styling */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .project-item {
            background: var(--bg-color);
            padding: 20px;
            border-radius: 8px;
            border-left: 5px solid var(--secondary-color);
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .project-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .project-item h3 {
            color: var(--primary-color);
            margin-top: 0;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        /* Zoom Announcement */
        .zoom-announcement {
            background: linear-gradient(135deg, #4299e1, #3182ce);
            color: white;
            padding: 2rem;
            border-radius: 10px;
            text-align: center;
            margin-bottom: 2rem;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(66, 153, 225, 0.4); }
            70% { box-shadow: 0 0 0 15px rgba(66, 153, 225, 0); }
            100% { box-shadow: 0 0 0 0 rgba(66, 153, 225, 0); }
        }

        /* Contact Section */
        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 15px;
            font-size: 1.1rem;
        }

        .contact-info a {
            color: var(--secondary-color);
            text-decoration: none;
            font-weight: bold;
        }

        .contact-info i {
            width: 30px;
            color: var(--primary-color);
        }

        footer {
            background-color: #1a202c;
            color: #cbd5e0;
            text-align: center;
            padding: 2rem 0;
            margin-top: 3rem;
        }

        @media (max-width: 768px) {
            nav { flex-direction: column; text-align: center; }
            header h1 { font-size: 2.2rem; }
        }
    </style>
</head>
<body>

    <header>
    <div class="header-overlay">
        <img src="https://media.licdn.com/dms/image/v2/D4E22AQF9FFif8J6BMQ/feedshare-shrink_800/B4EZu4WdYoKYAg-/0/1768324460018?e=2147483647&v=beta&t=ptdjAD5smgGwz09zkas39n99Wmg_1X4i41kWmfLf1dw"
        alt="Via Scientia Logo"
        class="logo">

        <h1>Via Scientia</h1>

        <p>
            Rruga drejt dijes, inovacionit dhe shkencës për të rinjtë.
        </p>

        <div class="flag-banner">
            <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/36/Flag_of_Albania.svg/250px-Flag_of_Albania.svg.png">
        </div>
    </div>
</header>

    <nav>
        <a href="#rreth-nesh"><i class="fas fa-info-circle"></i> Rreth Nesh</a>
        <a href="#misioni"><i class="fas fa-bullseye"></i> Misioni</a>
        <a href="#ekipi"><i class="fas fa-users"></i> Ekipi</a>
        <a href="#projektet"><i class="fas fa-flask"></i> Projektet</a>
        <a href="#kontakt"><i class="fas fa-envelope"></i> Kontakt</a>
    </nav>

    <div class="container">

        <div class="zoom-announcement">
            <h2><i class="fas fa-video"></i> Së shpejti: Takim Online në Zoom!</h2>
            <p>Jeni të interesuar të mësoni më shumë rreth shkencës, mjekësisë dhe inxhinierisë? Ne jemi duke përgatitur një diskutim të hapur online për të gjithë të interesuarit mbi tema të ndryshme shkencore.</p>
            <p>Së shpejti do të publikojmë datën dhe linkun. Qëndroni në kontakt në faqen tonë të Instagramit!</p>
        </div>

        <section id="rreth-nesh" class="section-card">
            <h2 class="section-title"><i class="fas fa-globe-europe"></i> Rreth Nesh & Shtrirja Gjeografike</h2>
            <p><strong>Via Scientia</strong> është një platformë dhe komunitet shkencor i themeluar me qëllimin për të afruar rininë me kërkimin shkencor. Ne besojmë se shkenca nuk i përket vetëm laboratorëve, por është një rrugëtim (via) i përditshëm i të menduarit kritik.</p>
            <p><strong>Ku ndodhemi?</strong> Nisma jonë ka filluar në <strong>Spanjë</strong>, por përmes fuqisë së internetit dhe rrjeteve tona, aktiviteti i Via Scientia tashmë po zgjerohet, duke përfshirë pjesëmarrës, studentë dhe kontribues nga <strong>Spanja, Vietnami, Guinea, Indonesia, Italia, Anglia, SHBA</strong> dhe së fundmi <strong>Shqipëria</strong>.</p>
        </section>

        <section id="misioni" class="section-card">
            <h2 class="section-title"><i class="fas fa-seedling"></i> Çfarë synojmë t'u mësojmë Gjeneratave të Reja?</h2>
            <p>Misioni ynë thelbësor është edukimi dhe frymëzimi i brezit të ri. Në një botë që ndryshon me shpejtësi, ne duam që të rinjtë të jenë krijuesit e së nesërmes, jo vetëm konsumatorë informacioni.</p>
            <ul>
                <li><strong>Mendim Kritik:</strong> Inkurajimi i të rinjve për të bërë pyetjet e duhura dhe për të kërkuar fakte të bazuara shkencërisht.</li>
                <li><strong>Kërkim Shkencor (Research):</strong> Trajnimi i studentëve dhe nxënësve mbi metodologjitë e kërkimit, si të shkruajnë punime shkencore dhe si të analizojnë të dhënat.</li>
                <li><strong>Inovacion & Zgjidhje:</strong> Orientimi i gjeneratave drejt zgjidhjes së problemeve reale mjekësore, mjedisore dhe teknologjike.</li>
            </ul>
        </section>

        <section id="ekipi" class="section-card">
            <h2 class="section-title"><i class="fas fa-user-graduate"></i> Ekipi Ynë</h2>
            <p>Via Scientia drejtohet nga një grup individësh të pasionuar pas shkencës dhe zhvillimit shoqëror.</p>
            <div class="team-grid">
                <div class="team-member">
                    <i class="fas fa-user-tie"></i>
                    <h3>Amanda Lutaj</h3>
                    <p><strong>Themeluese (Founder)</strong></p>
                    <p>Vizionare dhe drejtuese e nismës, e cila synon të bashkojë të rinjtë e talentuar drejt projekteve të mëdha shkencore.</p>
                </div>
                <div class="team-member">
                    <i class="fas fa-microscope"></i>
                    <h3>Ekipi i Hulumtuesve</h3>
                    <p><strong>Researchers,Designers, Outreach managers and Translator</strong></p>
                    <p>Një grup nxënësish dhe studentësh të dedikuar në analizimin e literaturës shkencore dhe kryerjen e kërkimeve inovative.</p>
                </div>
            </div>
        </section>

        <section id="projektet" class="section-card">
            <h2 class="section-title"><i class="fas fa-project-diagram"></i> Disa nga projektet që kemi realizuar</h2>
            <p>Përmes kërkimeve tona, ne trajtojmë çështje jetësore që prekin zhvillimin shkencor, mjekësor, mjedisor si dhe trashëgiminë tonë kulturore. Më poshtë gjenden disa nga hulumtimet tona të cilat mund t'i gjeni më të detajuara në <a href="https://instagram.com/via.scientia.al" target="_blank">Instagramin tonë</a>.</p>
            
            <div class="projects-grid">
                <div class="project-item">
                    <h3><i class="fas fa-brain"></i> Kërkimi mbi Neurologjinë</h3>
                    <p>Një hulumtim i thelluar i udhëhequr nga Amanda Lutaj mbi misteret e trurit të njeriut, rrjetet nervore dhe si funksionojnë proceset njohëse dhe sëmundjet neurodegjenerative. Synimi është ndërgjegjësimi i të rinjve mbi rëndësinë e shëndetit mendor dhe shkencave kognitive.</p>
                </div>
                
                <div class="project-item">
                    <h3><i class="fas fa-leaf"></i> Karburantet e Biodegradueshme</h3>
                    <p>Hulumtim mbi të ardhmen e energjisë së gjelbër dhe alternativave të qëndrueshme ndaj lëndëve djegëse fosile. Ne analizojmë potencialin e karburanteve miqësore me mjedisin që dekompozohen natyrshëm, duke ndihmuar në luftën kundër ndryshimeve klimatike.</p>
                </div>

                <div class="project-item">
                    <h3><i class="fas fa-landmark"></i> Historia Shqiptare</h3>
                    <p>Shkenca nuk është vetëm laboratorike. Kemi ndërmarrë nisma për të hulumtuar dhe ruajtur të dhëna të rëndësishme historike, duke i ftuar gjeneratat e reja të njohin rrënjët e tyre, trashëgiminë e pasur kulturore dhe rëndësinë e arkivimit të historisë kombëtare.</p>
                </div> <section class="section-card">
    <h2 class="section-title">
        <i class="fas fa-book-open"></i>
        Revistat & Publikimet Tona
    </h2>

    <p>
        Via Scientia publikon materiale edukative dhe hulumtime për të rinjtë e apasionuar pas shkencës, teknologjisë dhe inovacionit.
    </p>

    <div class="magazine-grid">

        <div class="magazine-card">
            <h3><i class="fas fa-file-alt"></i> Via Scientia Magazine</h3>

            <p>
                Eksploro revistën tonë interaktive me artikuj shkencorë, projekte dhe tema inovative.
            </p>

            <iframe src="https://heyzine.com/flip-book/ba86cef5ce.html"></iframe>

            <a href="https://heyzine.com/flip-book/ba86cef5ce.html?utm_source=ig&utm_medium=social&utm_content=link_in_bio&fbclid=PAZXh0bgNhZW0CMTEAc3J0YwZhcHBfaWQPOTM2NjE5NzQzMzkyNDU5AAGnoIIbqWd8upIRUHGHB_ShA4p1JpkC-LuOX7wgOnqXrwp16WXjOZeGR6bDZo4_aem_j-1D_DAl38lEGrPZ-kVmFg"
            target="_blank">
                Lexo Revistën
            </a>
        </div>

    </div>
</section>

                <div class="project-item">
                    <h3><i class="fas fa-vial"></i> Insulina Inteligjente</h3>
                    <p>Kërkim në kuadër të ASEF 2024. Zhvillimi i insulinës reaguese ndaj glukozës që imiton pankreasin, duke parandaluar rreziqet e hipoglicemisë përmes rregullimit automatik të glukozës në kohë reale.</p>
                </div>
            </div>
        </section>

        <section id="kontakt" class="section-card">
            <h2 class="section-title"><i class="fas fa-address-book"></i> Na Kontaktoni</h2>
            <p>Dëshironi t'i bashkoheni ekipit tonë, të merrni pjesë në takimet Zoom, apo keni pyetje? Na gjeni këtu:</p>
            <div class="contact-info">
                <div><i class="fab fa-instagram"></i> <strong>Instagram:</strong> <a href="https://instagram.com/via.scientia.al" target="_blank">@via.scientia.al</a></div>
                <div><i class="fas fa-phone-alt"></i> <strong>Telefoni:</strong> <a href="tel:+355697604013">069 760 4013</a></div>
                <div><i class="fas fa-envelope"></i> <strong>Email:</strong> <a href="mailto:amandalutajtod@turgutozal.edu.al">amandalutajtod@turgutozal.edu.al</a></div>
            </div>
        </section>

    </div>

    <footer>
        <p>&copy; 2024 - 2026 Via Scientia. Të gjitha të drejtat e rezervuara.</p>
        <p style="font-size: 0.9rem; margin-top: 10px;">Themeluar nga: Amanda Lutaj</p>
    </footer>
<script>
    // Smooth fade-in animation
    const cards = document.querySelectorAll('.section-card');

    const observer = new IntersectionObserver(entries => {
        entries.forEach(entry => {
            if(entry.isIntersecting){
                entry.target.style.opacity = "1";
                entry.target.style.transform = "translateY(0)";
            }
        });
    });

    cards.forEach(card => {
        card.style.opacity = "0";
        card.style.transform = "translateY(40px)";
        card.style.transition = "all 0.8s ease";
        observer.observe(card);
    });
</script>
</body>
</html>
