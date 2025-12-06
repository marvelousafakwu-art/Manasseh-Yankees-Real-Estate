/* script.js - Dynamic listing rendering, search, filters, modal, contact mailto
   Paste into a file named script.js
*/

const listings = [
  {
    id: "H-1001",
    title: "Charming 3-Bed Family Home",
    price: 250000,
    beds: 3,
    baths: 2,
    type: "house",
    city: "Riverdale",
    address: "15 Oak Street",
    sqft: 1400,
    img: "https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?q=80&w=900&auto=format&fit=crop&ixlib=rb-4.0.3&s=8b9d9d3d",
    description: "A lovely family home with a sunny garden, open-plan kitchen, and spacious living area. Close to schools and transit."
  },
  {
    id: "A-2291",
    title: "Urban 2-Bed Apartment",
    price: 125000,
    beds: 2,
    baths: 1,
    type: "apartment",
    city: "Metro City",
    address: "Unit 5B, Central Ave",
    sqft: 830,
    img: "https://images.unsplash.com/photo-1493809842364-78817add7ffb?q=80&w=900&auto=format&fit=crop&ixlib=rb-4.0.3&s=41d2aea2",
    description: "Modern apartment featuring hardwood floors, updated kitchen, and easy access to downtown amenities."
  },
  {
    id: "C-3042",
    title: "Luxury 4-Bed Condo",
    price: 470000,
    beds: 4,
    baths: 3,
    type: "condo",
    city: "Lakeside",
    address: "Tower 2, Lakeside Blvd",
    sqft: 2200,
    img: "https://images.unsplash.com/photo-1505691723518-36a9ae0a8de5?q=80&w=900&auto=format&fit=crop&ixlib=rb-4.0.3&s=0b2e1d1a",
    description: "High-end condo with panoramic views, gym access, and secure parking."
  },
  {
    id: "H-5017",
    title: "Cozy 1-Bed Cottage",
    price: 68000,
    beds: 1,
    baths: 1,
    type: "house",
    city: "Baytown",
    address: "7 Seaside Ln",
    sqft: 620,
    img: "https://images.unsplash.com/photo-1505692794400-8b6f3f0d4a6d?q=80&w=900&auto=format&fit=crop&ixlib=rb-4.0.3&s=7df5f0f7",
    description: "A small seaside cottage perfect for a weekend retreat or first-time homeowner."
  },
  {
    id: "A-7783",
    title: "Bright Studio Apartment",
    price: 42000,
    beds: 0,
    baths: 1,
    type: "apartment",
    city: "Downtown",
    address: "Loft 2A, Market St",
    sqft: 410,
    img: "https://images.unsplash.com/photo-1549187774-b4e9f04280d7?q=80&w=900&auto=format&fit=crop&ixlib=rb-4.0.3&s=4b0b5c4e",
    description: "Compact and efficient studio in the heart of the city — great rental potential."
  }
];

// DOM Elements
const cardsEl = document.getElementById("cards");
const qEl = document.getElementById("q");
const typeEl = document.getElementById("type");
const bedsEl = document.getElementById("beds");
const priceEl = document.getElementById("price");
const searchBtn = document.getElementById("searchBtn");
const clearBtn = document.getElementById("clearBtn");
const resetBtn = document.getElementById("resetBtn");
const noResultsEl = document.getElementById("noResults");
const sortEl = document.getElementById("sort");
const modal = document.getElementById("modal");
const modalBody = document.getElementById("modalBody");
const modalClose = document.getElementById("modalClose");

// Utility formatting
const fmt = n => n.toLocaleString(undefined, {style:'currency',currency:'USD',maximumFractionDigits:0});

// Render functions
function renderCards(list) {
  cardsEl.innerHTML = "";
  if (!list.length) {
    noResultsEl.hidden = false;
    return;
  } else {
    noResultsEl.hidden = true;
  }

  list.forEach(prop => {
    const card = document.createElement("article");
    card.className = "card";
    card.innerHTML = `
      <img loading="lazy" alt="${escapeHtml(prop.title)}" src="${prop.img}" />
      <div class="card-body">
        <h3 class="card-title">${escapeHtml(prop.title)}</h3>
        <div class="card-meta">${escapeHtml(prop.city)} • ${prop.type.charAt(0).toUpperCase()+prop.type.slice(1)} • ${prop.sqft} sqft</div>
        <p class="card-price">${fmt(prop.price)}</p>
      </div>
      <div class="card-footer">
        <small>${prop.beds} bd • ${prop.baths} ba</small>
        <div>
          <button class="btn-secondary" onclick="openDetail('${prop.id}')">View</button>
        </div>
      </div>
    `;
    cardsEl.appendChild(card);
  });
}

// Filtering & searching
function filterListings() {
  let res = [...listings];
  const q = qEl.value.trim().toLowerCase();
  const type = typeEl.value;
  const beds = bedsEl.value;
  const price = priceEl.value;
  const sortVal = sortEl.value;

  if (q) {
    res = res.filter(p => {
      return [p.title, p.city, p.address, p.description].join(" ").toLowerCase().includes(q);
    });
  }
  if (type !== "any") res = res.filter(p => p.type === type);
  if (beds !== "any") res = res.filter(p => p.beds >= Number(beds));
  if (price !== "any") res = res.filter(p => p.price <= Number(price));

  // Sorting
  if (sortVal === "price-asc") res.sort((a,b)=>a.price-b.price);
  if (sortVal === "price-desc") res.sort((a,b)=>b.price-a.price);
  if (sortVal === "beds-desc") res.sort((a,b)=>b.beds-b.beds);

  return res;
}

// Event handlers
searchBtn.addEventListener("click", ()=> renderCards(filterListings()));
clearBtn.addEventListener("click", ()=> {
  qEl.value = ""; typeEl.value = "any"; bedsEl.value = "any"; priceEl.value = "any"; sortEl.value = "featured";
  renderCards(listings);
});
resetBtn && resetBtn.addEventListener("click", ()=> {
  qEl.value = ""; typeEl.value = "any"; bedsEl.value = "any"; priceEl.value = "any"; sortEl.value = "featured";
  renderCards(listings);
});
sortEl.addEventListener("change", ()=> renderCards(filterListings()));

// Modal functions
function openDetail(id) {
  const prop = listings.find(p => p.id === id);
  if (!prop) return;
  modalBody.innerHTML = `
    <div class="modal-body">
      <img src="${prop.img}" alt="${escapeHtml(prop.title)}" />
      <div class="modal-details">
        <h2 id="modalTitle">${escapeHtml(prop.title)}</h2>
        <p class="card-meta">${escapeHtml(prop.address)}, ${escapeHtml(prop.city)}</p>
        <p><strong>Price:</strong> ${fmt(prop.price)}</p>
        <p><strong>Beds:</strong> ${prop.beds} • <strong>Baths:</strong> ${prop.baths} • <strong>Area:</strong> ${prop.sqft} sqft</p>
        <p>${escapeHtml(prop.description)}</p>
        <p><strong>Listing ID:</strong> ${prop.id}</p>
        <p>
          <a class="btn-primary" href="mailto:hello@havenhomes.example.com?subject=Inquiry%20about%20${encodeURIComponent(prop.id)}&body=${encodeURIComponent('I am interested in ' + prop.title + ' (ID: ' + prop.id + '). Please contact me with more details.')}" >Contact about this property</a>
        </p>
      </div>
    </div>
  `;
  modal.setAttribute('aria-hidden','false');
}

modalClose.addEventListener('click', ()=> {
  modal.setAttribute('aria-hidden','true');
});
modal.addEventListener('click', (e)=> {
  if (e.target === modal) modal.setAttribute('aria-hidden','true');
});

// Contact form (mailto)
function submitContact(e) {
  e.preventDefault();
  const name = document.getElementById('c_name').value.trim();
  const email = document.getElementById('c_email').value.trim();
  const message = document.getElementById('c_message').value.trim();

  if (!name || !email || !message) {
    alert('Please fill all fields.');
    return;
  }

  const subject = encodeURIComponent(`Website contact from ${name}`);
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\n\nMessage:\n${message}`);
  // Using mailto so no backend is required
  window.location.href = `mailto:hello@havenhomes.example.com?subject=${subject}&body=${body}`;
}

// Init
document.addEventListener('DOMContentLoaded', ()=> {
  renderCards(listings);
  document.getElementById('year').textContent = new Date().getFullYear();
  // nav toggle for small screens
  document.getElementById('navToggle').addEventListener('click', ()=>{
    const n = document.getElementById('mainNav');
    if (n.style.display === 'flex') n.style.display = 'none';
    else n.style.display = 'flex';
  });
});

// small helper to escape HTML
function escapeHtml(s){
  if(!s) return '';
  return s.replace(/[&<>"']/g, function(m){ return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":"&#39;"}[m]; });
}
