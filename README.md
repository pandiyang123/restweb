# Ex.07 Restaurant Website
## Date: 03-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:

### index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Olive &amp; Tide | Coastal Mediterranean Kitchen</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="topbar">
    <div class="wrap topbar-inner">
      <a href="index.html" class="logo">
        <span class="logo-badge">O</span>
        <span>
          <span class="logo-title">Olive &amp; Tide</span>
          <span class="logo-tag">Coastal Mediterranean Kitchen</span>
        </span>
      </a>
      <nav aria-label="Main Navigation">
        <ul class="nav-menu">
          <li><a href="index.html" class="active">Home</a></li>
          <li><a href="menu.html">Menu</a></li>
          <li><a href="admin.html">Administration</a></li>
          <li><a href="contact.html">Contact Us</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="split-hero">
      <div class="wrap hero-grid">
        <div>
          <span class="kicker">Sunlit Coastal Dining &bull; Besant Nagar</span>
          <h1>Fresh Sea Breeze, Cold-Pressed Olive Oil &amp; Honest Flavor</h1>
          <p>
            Welcome to Olive &amp; Tide â€” an airy coastal kitchen celebrating Mediterranean mezze, wood-fired flatbreads, and daily catch seafood plated with vibrant herbs.
          </p>
          <div class="hero-cta-row">
            <a href="menu.html" class="btn btn-coral">Browse the Menu</a>
            <a href="contact.html" class="btn btn-outline">Book a Table</a>
          </div>
          <div class="hero-stats">
            <div>
              <strong>12 PM â€“ 11 PM</strong>
              <span>Open All Week</span>
            </div>
            <div>
              <strong>100% Fresh</strong>
              <span>Local Daily Catch</span>
            </div>
            <div>
              <strong>Terrace View</strong>
              <span>Seaside Seating</span>
            </div>
          </div>
        </div>
        <div class="hero-media">
          <img src="images/hero.jpg" alt="Sunlit Mediterranean terrace dining area at Olive and Tide" class="hero-photo">
          <div class="hero-float-card">
            <strong>Sunset Mezze Hour</strong>
            <span>Daily 4:30 PM â€“ 7:00 PM on the Terrace</span>
          </div>
        </div>
      </div>
    </section>

    <section class="block">
      <div class="wrap">
        <div class="block-head">
          <div>
            <span class="kicker">What We Offer</span>
            <h2>Crafted Around Coastal Hospitality</h2>
          </div>
          <p>Whether you drop in for a sunny brunch or host an intimate seaside dinner, we make every gathering effortless.</p>
        </div>
        <div class="pillar-grid">
          <article class="pillar-card">
            <div class="pillar-num">01</div>
            <h3>Terrace &amp; Courtyard Dining</h3>
            <p>Whitewashed stone arches, sea breezes, and relaxed table service designed for unhurried meals with friends.</p>
          </article>
          <article class="pillar-card">
            <div class="pillar-num">02</div>
            <h3>Daily Seafood Market</h3>
            <p>Line-caught fish and prawns delivered every morning, grilled over olive wood with lemon and wild oregano.</p>
          </article>
          <article class="pillar-card">
            <div class="pillar-num">03</div>
            <h3>Artisanal Bakery &amp; Mezze</h3>
            <p>Sourdough pita, za'atar flatbreads, and small-batch dips freshly prepared throughout the day.</p>
          </article>
          <article class="pillar-card">
            <div class="pillar-num">04</div>
            <h3>Boutique Event Hosting</h3>
            <p>Curated sharing-style Mediterranean feasts for birthdays, bridal showers, and sunset corporate mixers.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="block block-tint">
      <div class="wrap">
        <div class="block-head">
          <div>
            <span class="kicker">Kitchen Favorites</span>
            <h2>Most-Loved Coastal Plates</h2>
          </div>
          <a href="menu.html" class="btn btn-outline">See Full Menu</a>
        </div>
        <div class="plate-grid">
          <article class="plate-card">
            <div class="plate-img-box">
              <img src="images/dish-flatbread.jpg" alt="Roasted Fig and Feta Flatbread on olive wood board">
              <span class="plate-tag veg">Wood-Fired &bull; Veg</span>
            </div>
            <div class="plate-content">
              <div class="plate-row">
                <h3>Roasted Fig &amp; Feta Flatbread</h3>
                <span class="price">&#8377;440</span>
              </div>
              <p>Crisp sourdough flatbread with whipped feta, caramelized shallots, honey-roasted figs, wild arugula, and toasted pine nuts.</p>
            </div>
          </article>

          <article class="plate-card">
            <div class="plate-img-box">
              <img src="images/dish-seabass.jpg" alt="Grilled Mediterranean Sea Bass with cherry tomatoes and lemon">
              <span class="plate-tag sea">Chef's Catch</span>
            </div>
            <div class="plate-content">
              <div class="plate-row">
                <h3>Grilled Coastal Sea Bass</h3>
                <span class="price">&#8377;740</span>
              </div>
              <p>Char-grilled fillet finished with blistered cherry tomatoes, caper berries, wild oregano, and cold-pressed olive oil.</p>
            </div>
          </article>

          <article class="plate-card">
            <div class="plate-img-box">
              <img src="images/dish-baklava.jpg" alt="Pistachio Honey Baklava with Greek yogurt gelato">
              <span class="plate-tag veg">Sweet Finale</span>
            </div>
            <div class="plate-content">
              <div class="plate-row">
                <h3>Pistachio Honey Baklava</h3>
                <span class="price">&#8377;320</span>
              </div>
              <p>Crisp phyllo layers soaked in orange-blossom honey, topped with crushed pistachios and Greek yogurt gelato.</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="block">
      <div class="wrap">
        <div class="coastal-cta">
          <div>
            <h2>Reserve Your Table by the Terrace</h2>
            <p>Weekend sunset tables fill up quickly. Book ahead online or call our reception desk for group seating.</p>
          </div>
          <a href="contact.html" class="btn btn-coral">Make a Reservation</a>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="wrap footer-row">
      <p>&copy; 2026 Olive &amp; Tide Coastal Kitchen. Designed &amp; Developed for Ex.07 Web Application Development.</p>
      <div class="footer-nav">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>
</body>
</html>
```

### menu.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Menu | Olive &amp; Tide</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="topbar">
    <div class="wrap topbar-inner">
      <a href="index.html" class="logo">
        <span class="logo-badge">O</span>
        <span>
          <span class="logo-title">Olive &amp; Tide</span>
          <span class="logo-tag">Coastal Mediterranean Kitchen</span>
        </span>
      </a>
      <nav aria-label="Main Navigation">
        <ul class="nav-menu">
          <li><a href="index.html">Home</a></li>
          <li><a href="menu.html" class="active">Menu</a></li>
          <li><a href="admin.html">Administration</a></li>
          <li><a href="contact.html">Contact Us</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="page-intro">
      <div class="wrap">
        <span class="kicker">Mediterranean Table</span>
        <h1>Our Seasonal Menu</h1>
        <p>Bright coastal ingredients, house-baked sourdough flatbreads, and fresh seafood prepared simply and thoughtfully.</p>
      </div>
    </section>

    <section class="block">
      <div class="wrap">
        <div class="menu-group">
          <div class="menu-group-head">
            <h2>Featured Coastal Plates</h2>
            <span class="menu-divider"></span>
          </div>
          <div class="plate-grid">
            <article class="plate-card">
              <div class="plate-img-box">
                <img src="images/dish-flatbread.jpg" alt="Roasted Fig and Feta Flatbread">
                <span class="plate-tag veg">Wood-Fired &bull; Veg</span>
              </div>
              <div class="plate-content">
                <div class="plate-row">
                  <h3>Roasted Fig &amp; Feta Flatbread</h3>
                  <span class="price">&#8377;440</span>
                </div>
                <p>Crisp sourdough flatbread with whipped feta, caramelized shallots, honey-roasted figs, wild arugula, and pine nuts.</p>
              </div>
            </article>

            <article class="plate-card">
              <div class="plate-img-box">
                <img src="images/dish-seabass.jpg" alt="Grilled Coastal Sea Bass">
                <span class="plate-tag sea">Seafood</span>
              </div>
              <div class="plate-content">
                <div class="plate-row">
                  <h3>Grilled Coastal Sea Bass</h3>
                  <span class="price">&#8377;740</span>
                </div>
                <p>Line-caught sea bass grilled over olive wood with blistered cherry tomatoes, capers, charred lemon, and oregano.</p>
              </div>
            </article>

            <article class="plate-card">
              <div class="plate-img-box">
                <img src="images/dish-pasta.jpg" alt="Lemon Garlic Prawn Linguine">
                <span class="plate-tag sea">House Pasta</span>
              </div>
              <div class="plate-content">
                <div class="plate-row">
                  <h3>Lemon Garlic Prawn Linguine</h3>
                  <span class="price">&#8377;610</span>
                </div>
                <p>Bronze-die linguine tossed with tiger prawns, Amalfi lemon zest, roasted garlic, chili flakes, and aged pecorino.</p>
              </div>
            </article>

            <article class="plate-card">
              <div class="plate-img-box">
                <img src="images/dish-baklava.jpg" alt="Pistachio Honey Baklava">
                <span class="plate-tag veg">Dessert &bull; Veg</span>
              </div>
              <div class="plate-content">
                <div class="plate-row">
                  <h3>Pistachio Honey Baklava</h3>
                  <span class="price">&#8377;320</span>
                </div>
                <p>Golden layered phyllo with crushed emerald pistachios, floral honey syrup, rose petals, and Greek yogurt gelato.</p>
              </div>
            </article>
          </div>
        </div>

        <div class="menu-group">
          <div class="menu-group-head">
            <h2>Cold &amp; Warm Mezze</h2>
            <span class="menu-divider"></span>
          </div>
          <div class="menu-rows">
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Smoked Eggplant Baba Ghanoush</h3>
                <span class="price">&#8377;290</span>
              </div>
              <p>Fire-charred aubergine folded with tahini, pomegranate jewels, sumac, and house-baked sesame pita.</p>
            </div>
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Grilled Halloumi &amp; Citrus Salad</h3>
                <span class="price">&#8377;370</span>
              </div>
              <p>Golden seared Cypriot halloumi over blood orange segments, fennel, mint leaves, and honey-mustard drizzle.</p>
            </div>
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Crispy Zucchini Fritters</h3>
                <span class="price">&#8377;310</span>
              </div>
              <p>Light herb-studded courgette patties served with cool cucumber-dill tzatziki and lemon zest.</p>
            </div>
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Harissa Spiced Baby Potatoes</h3>
                <span class="price">&#8377;280</span>
              </div>
              <p>Smashed roasted potatoes glazed in house rose-harissa oil and garnished with labneh and chives.</p>
            </div>
          </div>
        </div>

        <div class="menu-group">
          <div class="menu-group-head">
            <h2>Coastal Mains &amp; Grills</h2>
            <span class="menu-divider"></span>
          </div>
          <div class="menu-rows">
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Herb-Crusted Chicken Souvlaki</h3>
                <span class="price">&#8377;520</span>
              </div>
              <p>Oregano and lemon marinated skewers served with saffron rice pilaf, charred tomato, and garlic toum.</p>
            </div>
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Spinach &amp; Ricotta Spanakopita</h3>
                <span class="price">&#8377;430</span>
              </div>
              <p>Flaky hand-rolled phyllo pie filled with wilted spinach, fresh dill, ricotta, and crumbled Greek feta.</p>
            </div>
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Chermoula Grilled Kingfish</h3>
                <span class="price">&#8377;680</span>
              </div>
              <p>North African herb-marinated kingfish steak paired with warm couscous salad and preserved lemon.</p>
            </div>
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Roasted Eggplant Moussaka</h3>
                <span class="price">&#8377;460</span>
              </div>
              <p>Layered roasted aubergine, spiced lentil ragÃ¹, and golden nutmeg bÃ©chamel baked in a stoneware dish.</p>
            </div>
          </div>
        </div>

        <div class="menu-group">
          <div class="menu-group-head">
            <h2>Refreshers &amp; Desserts</h2>
            <span class="menu-divider"></span>
          </div>
          <div class="menu-rows">
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Rosemary Grapefruit Spritz</h3>
                <span class="price">&#8377;220</span>
              </div>
              <p>Fresh ruby grapefruit juice topped with sparkling botanical tonic and a torched rosemary sprig.</p>
            </div>
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Aegean Mint Lemonade</h3>
                <span class="price">&#8377;180</span>
              </div>
              <p>Crushed garden mint blended with freshly squeezed lime, sea salt pinch, and chilled spring water.</p>
            </div>
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Orange Blossom Panna Cotta</h3>
                <span class="price">&#8377;290</span>
              </div>
              <p>Silky cream custard infused with orange blossom water, topped with poached figs and toasted almonds.</p>
            </div>
            <div class="menu-entry">
              <div class="menu-entry-top">
                <h3>Greek FrappÃ© Iced Coffee</h3>
                <span class="price">&#8377;210</span>
              </div>
              <p>Velvety whipped coastal iced espresso lightly sweetened with raw cane sugar over crystal ice.</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="wrap footer-row">
      <p>&copy; 2026 Olive &amp; Tide Coastal Kitchen. Designed &amp; Developed for Ex.07 Web Application Development.</p>
      <div class="footer-nav">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>
</body>
</html>
```

### admin.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Administration | Olive &amp; Tide</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="topbar">
    <div class="wrap topbar-inner">
      <a href="index.html" class="logo">
        <span class="logo-badge">O</span>
        <span>
          <span class="logo-title">Olive &amp; Tide</span>
          <span class="logo-tag">Coastal Mediterranean Kitchen</span>
        </span>
      </a>
      <nav aria-label="Main Navigation">
        <ul class="nav-menu">
          <li><a href="index.html">Home</a></li>
          <li><a href="menu.html">Menu</a></li>
          <li><a href="admin.html" class="active">Administration</a></li>
          <li><a href="contact.html">Contact Us</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="page-intro">
      <div class="wrap">
        <span class="kicker">Our Crew</span>
        <h1>Leadership &amp; Kitchen Team</h1>
        <p>Meet the culinary creators and hospitality leaders who bring Mediterranean warmth to our coastal dining room every day.</p>
      </div>
    </section>

    <section class="block">
      <div class="wrap">
        <div class="staff-grid">
          <article class="staff-card">
            <div class="staff-header">
              <div class="staff-monogram" aria-hidden="true">KV</div>
              <div>
                <span class="staff-title">Founder &amp; Director</span>
                <h3>Kavya Venkat</h3>
              </div>
            </div>
            <p>Restaurateur inspired by coastal Mediterranean dining culture, dedicated to ethical seafood sourcing and relaxed guest experiences.</p>
          </article>

          <article class="staff-card">
            <div class="staff-header">
              <div class="staff-monogram" aria-hidden="true">NM</div>
              <div>
                <span class="staff-title">Culinary Director</span>
                <h3>Nikhil Menon</h3>
              </div>
            </div>
            <p>Former coastal resort head chef specializing in Aegean seafood, olive-wood grilling, and bright seasonal herb pairings.</p>
          </article>

          <article class="staff-card">
            <div class="staff-header">
              <div class="staff-monogram" aria-hidden="true">AS</div>
              <div>
                <span class="staff-title">Head Baker &amp; Mezze Chef</span>
                <h3>Ananya Sengupta</h3>
              </div>
            </div>
            <p>Artisan sourdough baker behind our blistered flatbreads, pita pockets, and daily small-batch Mediterranean dips.</p>
          </article>

          <article class="staff-card">
            <div class="staff-header">
              <div class="staff-monogram" aria-hidden="true">VJ</div>
              <div>
                <span class="staff-title">Beverage &amp; Pastry Lead</span>
                <h3>Vikram Joseph</h3>
              </div>
            </div>
            <p>Crafts botanical zero-proof spritzes, coastal iced coffees, and floral honey desserts infused with citrus and pistachios.</p>
          </article>

          <article class="staff-card">
            <div class="staff-header">
              <div class="staff-monogram" aria-hidden="true">TR</div>
              <div>
                <span class="staff-title">General Manager</span>
                <h3>Tanvi Rajendran</h3>
              </div>
            </div>
            <p>Leads front-of-house hospitality, team training, and daily dining operations to ensure every table feels welcome.</p>
          </article>

          <article class="staff-card">
            <div class="staff-header">
              <div class="staff-monogram" aria-hidden="true">SP</div>
              <div>
                <span class="staff-title">Private Events Coordinator</span>
                <h3>Siddharth Pillai</h3>
              </div>
            </div>
            <p>Plans bespoke terrace gatherings, family celebrations, and custom Mediterranean banquet menus tailored to each host.</p>
          </article>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="wrap footer-row">
      <p>&copy; 2026 Olive &amp; Tide Coastal Kitchen. Designed &amp; Developed for Ex.07 Web Application Development.</p>
      <div class="footer-nav">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>
</body>
</html>
```

### contact.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact Us | Olive &amp; Tide</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="topbar">
    <div class="wrap topbar-inner">
      <a href="index.html" class="logo">
        <span class="logo-badge">O</span>
        <span>
          <span class="logo-title">Olive &amp; Tide</span>
          <span class="logo-tag">Coastal Mediterranean Kitchen</span>
        </span>
      </a>
      <nav aria-label="Main Navigation">
        <ul class="nav-menu">
          <li><a href="index.html">Home</a></li>
          <li><a href="menu.html">Menu</a></li>
          <li><a href="admin.html">Administration</a></li>
          <li><a href="contact.html" class="active">Contact Us</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="page-intro">
      <div class="wrap">
        <span class="kicker">Plan Your Visit</span>
        <h1>Contact &amp; Table Reservations</h1>
        <p>Join us steps from Elliot's Beach for lunch, sunset mezze, or dinner. Reach out anytime for group bookings.</p>
      </div>
    </section>

    <section class="block">
      <div class="wrap contact-layout">
        <div class="card-box">
          <h2>Find Us by the Coast</h2>
          <p class="card-lead">Open-air terrace seating, wheelchair access, and dedicated guest parking right behind the courtyard.</p>
          <ul class="detail-stack">
            <li class="detail-row">
              <span class="detail-dot" aria-hidden="true">&#128205;</span>
              <div>
                <strong>Location</strong>
                <span>18 Sea Breeze Promenade, 4th Avenue, Besant Nagar, Chennai â€“ 600090</span>
              </div>
            </li>
            <li class="detail-row">
              <span class="detail-dot" aria-hidden="true">&#128222;</span>
              <div>
                <strong>Reservations Desk</strong>
                <span>+91 44 2491 7720 &bull; +91 98409 33182</span>
              </div>
            </li>
            <li class="detail-row">
              <span class="detail-dot" aria-hidden="true">&#9993;</span>
              <div>
                <strong>Email</strong>
                <span>hello@oliveandtide.in</span>
              </div>
            </li>
            <li class="detail-row">
              <span class="detail-dot" aria-hidden="true">&#128339;</span>
              <div>
                <strong>Dining Hours</strong>
                <span>Mon â€“ Thu: 12:00 PM â€“ 10:30 PM</span>
                <span>Fri â€“ Sun: 11:30 AM â€“ 11:30 PM</span>
              </div>
            </li>
          </ul>
        </div>

        <div class="card-box">
          <h2>Book a Table</h2>
          <p class="card-lead">Choose your seating preference and date â€” we will confirm your booking via SMS or email.</p>
          <form action="#" method="post" class="booking-form">
            <div class="two-col">
              <div class="input-group">
                <label for="full-name">Your Name</label>
                <input type="text" id="full-name" name="name" placeholder="e.g. Divya Krishnan" required>
              </div>
              <div class="input-group">
                <label for="mobile">Mobile Number</label>
                <input type="tel" id="mobile" name="phone" placeholder="+91 98400 12345" required>
              </div>
            </div>

            <div class="input-group">
              <label for="email-id">Email Address</label>
              <input type="email" id="email-id" name="email" placeholder="name@example.com" required>
            </div>

            <div class="two-col">
              <div class="input-group">
                <label for="booking-date">Date</label>
                <input type="date" id="booking-date" name="date" required>
              </div>
              <div class="input-group">
                <label for="seating">Seating Area</label>
                <select id="seating" name="seating">
                  <option value="terrace">Sea-Breeze Terrace</option>
                  <option value="courtyard">Olive Courtyard</option>
                  <option value="indoor">Indoor Dining Room</option>
                </select>
              </div>
            </div>

            <div class="input-group">
              <label for="message">Notes or Dietary Needs</label>
              <textarea id="message" name="notes" placeholder="Allergies, high chair request, anniversary table..."></textarea>
            </div>

            <button type="submit" class="btn btn-navy">Request Reservation</button>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="wrap footer-row">
      <p>&copy; 2026 Olive &amp; Tide Coastal Kitchen. Designed &amp; Developed for Ex.07 Web Application Development.</p>
      <div class="footer-nav">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>
</body>
</html>
```

### styles.css
```css
/* ==========================================================================
   Olive & Tide â€” Coastal Mediterranean Kitchen
   Ex.07 Restaurant Website Stylesheet
   ========================================================================== */

:root {
  --bg-page: #f7faf9;
  --bg-soft: #eaf1ee;
  --bg-white: #ffffff;
  --navy: #102a43;
  --navy-light: #243b53;
  --olive: #4d7c4f;
  --olive-soft: #e6f0e6;
  --coral: #d96b43;
  --coral-hover: #be5530;
  --coral-soft: #fbece6;
  --text-main: #182b3a;
  --text-muted: #526575;
  --border-light: #d9e4e0;
  --shadow-soft: 0 8px 24px rgba(16, 42, 67, 0.06);
  --shadow-hover: 0 16px 36px rgba(16, 42, 67, 0.11);
  --radius-sm: 10px;
  --radius-md: 18px;
  --radius-lg: 26px;
  --container: 1180px;
}

*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: "Plus Jakarta Sans", "Segoe UI", system-ui, sans-serif;
  background-color: var(--bg-page);
  color: var(--text-main);
  line-height: 1.65;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

h1, h2, h3, h4, .logo-title {
  font-family: "Cormorant Garamond", Georgia, serif;
  line-height: 1.15;
  color: var(--navy);
}

img {
  max-width: 100%;
  display: block;
}

a {
  color: inherit;
  text-decoration: none;
}

.wrap {
  width: min(92%, var(--container));
  margin-inline: auto;
}

/* ---------- Top Navigation (Light Coastal Bar) ---------- */
.topbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(247, 250, 249, 0.92);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border-light);
}

.topbar-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.95rem 0;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.7rem;
}

.logo-badge {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  background: var(--navy);
  color: #fff;
  display: grid;
  place-items: center;
  font-family: "Cormorant Garamond", Georgia, serif;
  font-size: 1.4rem;
  font-weight: 700;
  letter-spacing: 0.02em;
}

.logo-title {
  font-size: 1.55rem;
  font-weight: 700;
  display: block;
}

.logo-tag {
  font-size: 0.68rem;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: var(--olive);
  font-weight: 700;
  display: block;
}

.nav-menu {
  list-style: none;
  display: flex;
  align-items: center;
  gap: 1.65rem;
  flex-wrap: wrap;
}

.nav-menu a {
  font-size: 0.94rem;
  font-weight: 600;
  color: var(--text-muted);
  padding: 0.4rem 0;
  position: relative;
  transition: color 0.2s ease;
}

.nav-menu a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: 0;
  width: 0;
  height: 2px;
  background: var(--coral);
  transition: width 0.25s ease;
}

.nav-menu a:hover,
.nav-menu a.active {
  color: var(--navy);
}

.nav-menu a:hover::after,
.nav-menu a.active::after {
  width: 100%;
}

/* ---------- Buttons ---------- */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.82rem 1.7rem;
  border-radius: var(--radius-sm);
  font-weight: 600;
  font-size: 0.93rem;
  border: 1.5px solid transparent;
  cursor: pointer;
  transition: transform 0.2s ease, background-color 0.2s ease, color 0.2s ease, border-color 0.2s ease;
}

.btn:hover {
  transform: translateY(-2px);
}

.btn-coral {
  background: var(--coral);
  color: #fff;
}

.btn-coral:hover {
  background: var(--coral-hover);
}

.btn-navy {
  background: var(--navy);
  color: #fff;
}

.btn-navy:hover {
  background: var(--navy-light);
}

.btn-outline {
  border-color: var(--navy);
  color: var(--navy);
  background: transparent;
}

.btn-outline:hover {
  background: var(--navy);
  color: #fff;
}

/* ---------- Split Coastal Hero ---------- */
.split-hero {
  padding: 4rem 0 4.5rem;
  background: linear-gradient(180deg, var(--bg-soft) 0%, var(--bg-page) 100%);
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  gap: 3.25rem;
  align-items: center;
}

.kicker {
  display: inline-block;
  padding: 0.32rem 0.85rem;
  border-radius: 999px;
  background: var(--olive-soft);
  color: var(--olive);
  font-size: 0.76rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.14em;
  margin-bottom: 1.15rem;
}

.split-hero h1 {
  font-size: clamp(2.6rem, 4.8vw, 4.1rem);
  font-weight: 700;
  margin-bottom: 1.1rem;
}

.split-hero p {
  font-size: 1.04rem;
  color: var(--text-muted);
  margin-bottom: 1.9rem;
  max-width: 520px;
}

.hero-cta-row {
  display: flex;
  gap: 0.9rem;
  flex-wrap: wrap;
  margin-bottom: 2.25rem;
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--border-light);
}

.hero-stats strong {
  display: block;
  font-family: "Cormorant Garamond", Georgia, serif;
  font-size: 1.55rem;
  color: var(--navy);
}

.hero-stats span {
  font-size: 0.82rem;
  color: var(--text-muted);
}

.hero-media {
  position: relative;
}

.hero-photo {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-hover);
  border: 6px solid #fff;
}

.hero-float-card {
  position: absolute;
  bottom: -18px;
  left: 24px;
  background: #fff;
  padding: 0.9rem 1.25rem;
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-hover);
  border: 1px solid var(--border-light);
}

.hero-float-card strong {
  display: block;
  font-size: 0.92rem;
  color: var(--navy);
}

.hero-float-card span {
  font-size: 0.8rem;
  color: var(--olive);
  font-weight: 600;
}

/* ---------- Inner Page Header ---------- */
.page-intro {
  background: var(--bg-soft);
  border-bottom: 1px solid var(--border-light);
  padding: 3.75rem 0 3.25rem;
  text-align: center;
}

.page-intro h1 {
  font-size: clamp(2.2rem, 4vw, 3.3rem);
  margin-bottom: 0.65rem;
}

.page-intro p {
  color: var(--text-muted);
  max-width: 600px;
  margin-inline: auto;
  font-size: 1rem;
}

/* ---------- Sections ---------- */
.block {
  padding: 4.5rem 0;
}

.block-tint {
  background: var(--bg-soft);
}

.block-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 1.5rem;
  margin-bottom: 2.5rem;
  flex-wrap: wrap;
}

.block-head h2 {
  font-size: clamp(2rem, 3.4vw, 2.75rem);
}

.block-head p {
  color: var(--text-muted);
  max-width: 460px;
  font-size: 0.96rem;
}

/* ---------- Service Pillars ---------- */
.pillar-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
}

.pillar-card {
  background: var(--bg-white);
  border-radius: var(--radius-md);
  padding: 1.9rem 1.6rem;
  box-shadow: var(--shadow-soft);
  border-top: 4px solid var(--olive);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.pillar-card:nth-child(even) {
  border-top-color: var(--coral);
}

.pillar-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-hover);
}

.pillar-num {
  font-family: "Cormorant Garamond", Georgia, serif;
  font-size: 1.6rem;
  font-weight: 700;
  color: var(--coral);
  margin-bottom: 0.5rem;
}

.pillar-card h3 {
  font-size: 1.4rem;
  margin-bottom: 0.5rem;
}

.pillar-card p {
  font-size: 0.92rem;
  color: var(--text-muted);
}

/* ---------- Culinary Cards ---------- */
.plate-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.75rem;
}

.plate-card {
  background: var(--bg-white);
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: var(--shadow-soft);
  display: flex;
  flex-direction: column;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.plate-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-hover);
}

.plate-img-box {
  position: relative;
  height: 220px;
  overflow: hidden;
}

.plate-img-box img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.plate-card:hover .plate-img-box img {
  transform: scale(1.05);
}

.plate-tag {
  position: absolute;
  bottom: 0.85rem;
  left: 0.85rem;
  background: rgba(255, 255, 255, 0.94);
  color: var(--navy);
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  padding: 0.3rem 0.75rem;
  border-radius: 999px;
}

.plate-tag.veg {
  color: var(--olive);
}

.plate-tag.sea {
  color: var(--coral);
}

.plate-content {
  padding: 1.4rem 1.5rem 1.6rem;
  flex: 1;
}

.plate-row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 0.75rem;
  margin-bottom: 0.45rem;
}

.plate-row h3 {
  font-size: 1.38rem;
}

.price {
  font-weight: 700;
  font-size: 1.02rem;
  color: var(--coral);
  white-space: nowrap;
}

.plate-content p {
  font-size: 0.91rem;
  color: var(--text-muted);
}

/* ---------- Menu Lists ---------- */
.menu-group {
  margin-bottom: 3.5rem;
}

.menu-group:last-child {
  margin-bottom: 0;
}

.menu-group-head {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.6rem;
}

.menu-group-head h2 {
  font-size: 2rem;
  white-space: nowrap;
}

.menu-divider {
  height: 1px;
  background: var(--border-light);
  flex: 1;
}

.menu-rows {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
  gap: 1.25rem;
}

.menu-entry {
  background: var(--bg-white);
  border: 1px solid var(--border-light);
  border-radius: var(--radius-sm);
  padding: 1.25rem 1.4rem;
}

.menu-entry-top {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 1rem;
  margin-bottom: 0.35rem;
}

.menu-entry-top h3 {
  font-size: 1.25rem;
}

.menu-entry p {
  font-size: 0.89rem;
  color: var(--text-muted);
}

/* ---------- Coastal Banner CTA ---------- */
.coastal-cta {
  background: var(--navy);
  color: #eaf1ee;
  border-radius: var(--radius-lg);
  padding: 3rem 2.75rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 2rem;
  flex-wrap: wrap;
}

.coastal-cta h2 {
  color: #fff;
  font-size: clamp(1.85rem, 3vw, 2.5rem);
  margin-bottom: 0.45rem;
}

.coastal-cta p {
  color: #bdd0dc;
  max-width: 520px;
}

/* ---------- Team / Administration ---------- */
.staff-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
  gap: 1.75rem;
}

.staff-card {
  background: var(--bg-white);
  border-radius: var(--radius-md);
  padding: 2rem 1.75rem;
  box-shadow: var(--shadow-soft);
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  border: 1px solid var(--border-light);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.staff-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-hover);
}

.staff-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.35rem;
}

.staff-monogram {
  width: 60px;
  height: 60px;
  border-radius: 16px;
  background: var(--olive-soft);
  color: var(--olive);
  display: grid;
  place-items: center;
  font-family: "Cormorant Garamond", Georgia, serif;
  font-size: 1.55rem;
  font-weight: 700;
  flex-shrink: 0;
}

.staff-card:nth-child(even) .staff-monogram {
  background: var(--coral-soft);
  color: var(--coral);
}

.staff-title {
  display: block;
  font-size: 0.74rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: var(--olive);
}

.staff-card h3 {
  font-size: 1.45rem;
}

.staff-card p {
  font-size: 0.91rem;
  color: var(--text-muted);
}

/* ---------- Contact Page ---------- */
.contact-layout {
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  gap: 2.25rem;
  align-items: start;
}

.card-box {
  background: var(--bg-white);
  border: 1px solid var(--border-light);
  border-radius: var(--radius-md);
  padding: 2.25rem;
  box-shadow: var(--shadow-soft);
}

.card-box h2 {
  font-size: 1.9rem;
  margin-bottom: 0.5rem;
}

.card-lead {
  color: var(--text-muted);
  font-size: 0.94rem;
  margin-bottom: 1.65rem;
}

.detail-stack {
  list-style: none;
  display: grid;
  gap: 1.15rem;
}

.detail-row {
  display: flex;
  gap: 0.95rem;
  align-items: flex-start;
  padding: 0.95rem 1.05rem;
  background: var(--bg-page);
  border-radius: var(--radius-sm);
}

.detail-dot {
  width: 36px;
  height: 36px;
  border-radius: 10px;
  background: var(--coral-soft);
  color: var(--coral);
  display: grid;
  place-items: center;
  flex-shrink: 0;
  font-size: 1rem;
}

.detail-row strong {
  display: block;
  font-size: 0.9rem;
  color: var(--navy);
}

.detail-row span {
  display: block;
  font-size: 0.89rem;
  color: var(--text-muted);
}

.booking-form {
  display: grid;
  gap: 1.1rem;
}

.two-col {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
  gap: 1rem;
}

.input-group label {
  display: block;
  font-size: 0.84rem;
  font-weight: 600;
  color: var(--navy);
  margin-bottom: 0.38rem;
}

.input-group input,
.input-group select,
.input-group textarea {
  width: 100%;
  padding: 0.74rem 0.92rem;
  border: 1px solid var(--border-light);
  border-radius: var(--radius-sm);
  font: inherit;
  font-size: 0.93rem;
  background: var(--bg-page);
  color: var(--text-main);
  transition: border-color 0.2s ease, background-color 0.2s ease;
}

.input-group input:focus,
.input-group select:focus,
.input-group textarea:focus {
  outline: none;
  border-color: var(--olive);
  background: #fff;
}

.input-group textarea {
  min-height: 110px;
  resize: vertical;
}

/* ---------- Footer ---------- */
.footer {
  margin-top: auto;
  background: var(--navy);
  color: #bdd0dc;
  padding: 2.3rem 0;
}

.footer-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1.2rem;
  flex-wrap: wrap;
  font-size: 0.88rem;
}

.footer-nav {
  display: flex;
  gap: 1.25rem;
  flex-wrap: wrap;
}

.footer-nav a:hover {
  color: #fff;
}

/* ---------- Responsive ---------- */
@media (max-width: 860px) {
  .hero-grid,
  .contact-layout {
    grid-template-columns: 1fr;
  }

  .hero-float-card {
    position: static;
    margin-top: 1rem;
  }
}
```

## OUTPUT:

### Home Page
![Home Page](screenshots/home.png)

### Menu Page
![Menu Page](screenshots/menu.png)

### Administration Page
![Administration Page](screenshots/admin.png)

### Contact Us Page
![Contact Us Page](screenshots/contact.png)

## RESULT:
The program for designing a restaurant website using HTML and CSS is completed successfully.