<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="CartWala - India's Best Multi-Vendor eCommerce Platform. Shop Fashion, Electronics, Beauty & More at Best Prices.">
<meta name="keywords" content="cartwala, online shopping, fashion, electronics, beauty, india, ecommerce">
<title>CartWala - India's #1 Shopping Destination 🛍️</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800;900&family=Baloo+2:wght@700;800&display=swap" rel="stylesheet">
<style>
/* ===== CSS VARIABLES ===== */
:root {
  --primary: #FF4757;
  --primary-dark: #c0392b;
  --primary-light: #ff6b81;
  --accent: #1E90FF;
  --accent-dark: #0066cc;
  --dark: #2F3542;
  --dark2: #3d4452;
  --white: #ffffff;
  --off-white: #f8f9fa;
  --gray: #6c757d;
  --light-gray: #e9ecef;
  --border: #dee2e6;
  --success: #2ed573;
  --warning: #ffa502;
  --gold: #f9ca24;
  --bg: #f0f2f5;
  --card-bg: #ffffff;
  --navbar-bg: rgba(255,255,255,0.92);
  --text: #2F3542;
  --text-muted: #6c757d;
  --shadow: 0 4px 20px rgba(0,0,0,0.08);
  --shadow-lg: 0 12px 40px rgba(0,0,0,0.15);
  --shadow-hover: 0 20px 60px rgba(255,71,87,0.2);
  --radius: 16px;
  --radius-sm: 8px;
  --radius-lg: 24px;
  --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  --gradient: linear-gradient(135deg, #FF4757 0%, #ff6348 50%, #ff4081 100%);
  --gradient-blue: linear-gradient(135deg, #1E90FF 0%, #0066cc 100%);
  --gradient-gold: linear-gradient(135deg, #f9ca24 0%, #f0932b 100%);
}
[data-theme="dark"] {
  --bg: #1a1d24;
  --card-bg: #22262f;
  --navbar-bg: rgba(26,29,36,0.95);
  --text: #e8eaf6;
  --text-muted: #9ca3af;
  --border: #343a46;
  --light-gray: #2a2f3a;
  --off-white: #1e2229;
  --shadow: 0 4px 20px rgba(0,0,0,0.4);
  --shadow-lg: 0 12px 40px rgba(0,0,0,0.5);
  --white: #22262f;
}

/* ===== RESET & BASE ===== */
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{
  font-family:'Poppins',sans-serif;
  background:var(--bg);
  color:var(--text);
  transition:background 0.3s,color 0.3s;
  overflow-x:hidden;
}
a{text-decoration:none;color:inherit;}
button{cursor:pointer;border:none;background:none;font-family:'Poppins',sans-serif;}
img{max-width:100%;display:block;}
ul{list-style:none;}

/* ===== SCROLLBAR ===== */
::-webkit-scrollbar{width:6px;}
::-webkit-scrollbar-track{background:var(--bg);}
::-webkit-scrollbar-thumb{background:var(--primary);border-radius:3px;}

/* ===== UTILITY ===== */
.container{max-width:1280px;margin:0 auto;padding:0 20px;}
.flex{display:flex;align-items:center;}
.flex-between{display:flex;align-items:center;justify-content:space-between;}
.grid{display:grid;}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:10px 24px;border-radius:50px;font-weight:600;font-size:14px;transition:var(--transition);cursor:pointer;}
.btn-primary{background:var(--gradient);color:#fff;box-shadow:0 4px 15px rgba(255,71,87,0.4);}
.btn-primary:hover{transform:translateY(-2px);box-shadow:0 8px 25px rgba(255,71,87,0.5);}
.btn-outline{background:transparent;border:2px solid var(--primary);color:var(--primary);}
.btn-outline:hover{background:var(--gradient);color:#fff;border-color:transparent;}
.btn-blue{background:var(--gradient-blue);color:#fff;box-shadow:0 4px 15px rgba(30,144,255,0.4);}
.btn-blue:hover{transform:translateY(-2px);box-shadow:0 8px 25px rgba(30,144,255,0.5);}
.badge{display:inline-flex;align-items:center;justify-content:center;background:var(--primary);color:#fff;border-radius:50%;font-size:10px;font-weight:700;min-width:18px;height:18px;padding:0 4px;}
.tag{display:inline-block;padding:3px 10px;border-radius:50px;font-size:11px;font-weight:600;}
.tag-red{background:rgba(255,71,87,0.1);color:var(--primary);}
.tag-blue{background:rgba(30,144,255,0.1);color:var(--accent);}
.tag-green{background:rgba(46,213,115,0.1);color:#2ed573;}
.tag-gold{background:rgba(249,202,36,0.1);color:#c8a600;}
.section-title{font-size:24px;font-weight:800;color:var(--text);margin-bottom:4px;}
.section-sub{font-size:14px;color:var(--text-muted);margin-bottom:24px;}
.stars{color:var(--gold);font-size:13px;letter-spacing:1px;}

/* ===== TOAST ===== */
#toast-container{position:fixed;top:80px;right:20px;z-index:9999;display:flex;flex-direction:column;gap:10px;}
.toast{background:var(--card-bg);border-left:4px solid var(--primary);border-radius:var(--radius-sm);padding:14px 18px;box-shadow:var(--shadow-lg);font-size:14px;font-weight:500;max-width:300px;animation:slideInRight 0.3s ease,fadeOut 0.3s ease 2.7s forwards;}
.toast.success{border-left-color:var(--success);}
.toast.info{border-left-color:var(--accent);}
@keyframes slideInRight{from{transform:translateX(100px);opacity:0;}to{transform:translateX(0);opacity:1;}}
@keyframes fadeOut{to{opacity:0;transform:translateX(100px);}}

/* ===== NAVBAR ===== */
#navbar{
  position:fixed;top:0;left:0;right:0;z-index:1000;
  background:var(--navbar-bg);
  backdrop-filter:blur(20px);
  -webkit-backdrop-filter:blur(20px);
  border-bottom:1px solid rgba(255,71,87,0.1);
  transition:var(--transition);
}
.navbar-top{padding:12px 20px;max-width:1280px;margin:0 auto;display:flex;align-items:center;gap:20px;}
.logo{display:flex;align-items:center;gap:8px;font-family:'Baloo 2',cursive;font-size:26px;font-weight:800;color:var(--primary);white-space:nowrap;}
.logo span{color:var(--dark);} [data-theme="dark"] .logo span{color:var(--text);}
.logo-icon{width:38px;height:38px;background:var(--gradient);border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:20px;box-shadow:0 4px 12px rgba(255,71,87,0.4);}

.search-wrap{flex:1;max-width:600px;position:relative;}
.search-box{display:flex;align-items:center;background:var(--off-white);border:2px solid var(--border);border-radius:50px;overflow:hidden;transition:var(--transition);}
.search-box:focus-within{border-color:var(--primary);box-shadow:0 0 0 4px rgba(255,71,87,0.1);}
.search-cat{padding:0 12px;font-size:12px;font-weight:600;color:var(--text-muted);border-right:1px solid var(--border);background:transparent;cursor:pointer;white-space:nowrap;}
.search-input{flex:1;padding:10px 14px;background:transparent;border:none;outline:none;font-size:14px;color:var(--text);font-family:'Poppins',sans-serif;}
.search-input::placeholder{color:var(--text-muted);}
.search-voice,.search-btn{padding:8px 14px;border-radius:0 50px 50px 0;background:transparent;color:var(--text-muted);transition:var(--transition);}
.search-btn{background:var(--gradient);color:#fff;padding:8px 18px;border-radius:0 50px 50px 0;}
.search-btn:hover{opacity:0.9;}
.search-voice:hover{color:var(--primary);}
.search-suggestions{position:absolute;top:calc(100% + 8px);left:0;right:0;background:var(--card-bg);border-radius:var(--radius);box-shadow:var(--shadow-lg);border:1px solid var(--border);display:none;z-index:100;overflow:hidden;}
.search-suggestions.show{display:block;}
.suggestion-item{padding:10px 16px;display:flex;align-items:center;gap:10px;cursor:pointer;transition:var(--transition);font-size:14px;}
.suggestion-item:hover{background:var(--light-gray);}
.suggestion-icon{color:var(--text-muted);font-size:16px;}

.nav-actions{display:flex;align-items:center;gap:6px;margin-left:auto;}
.nav-btn{position:relative;padding:8px;border-radius:var(--radius-sm);transition:var(--transition);color:var(--text);font-size:20px;display:flex;flex-direction:column;align-items:center;gap:2px;}
.nav-btn:hover{background:var(--light-gray);color:var(--primary);}
.nav-btn .nav-label{font-size:9px;font-weight:600;color:var(--text-muted);}
.nav-btn .badge{position:absolute;top:2px;right:2px;}
.nav-btn-group{display:flex;gap:4px;align-items:center;}

.navbar-bottom{background:rgba(255,71,87,0.03);border-top:1px solid var(--border);padding:0 20px;}
.nav-links{display:flex;align-items:center;gap:0;max-width:1280px;margin:0 auto;overflow-x:auto;scrollbar-width:none;}
.nav-links::-webkit-scrollbar{display:none;}
.nav-link{padding:10px 16px;font-size:13px;font-weight:500;color:var(--text-muted);white-space:nowrap;transition:var(--transition);border-bottom:2px solid transparent;display:flex;align-items:center;gap:6px;}
.nav-link:hover,.nav-link.active{color:var(--primary);border-bottom-color:var(--primary);}
.nav-link.hot{color:var(--primary);font-weight:600;}

/* ===== MOBILE BOTTOM NAV ===== */
.mobile-bottom-nav{display:none;position:fixed;bottom:0;left:0;right:0;background:var(--card-bg);border-top:1px solid var(--border);z-index:999;padding:8px 0 env(safe-area-inset-bottom);box-shadow:0 -4px 20px rgba(0,0,0,0.1);}
.mob-nav-items{display:flex;justify-content:space-around;}
.mob-nav-item{display:flex;flex-direction:column;align-items:center;gap:3px;padding:4px 12px;font-size:10px;font-weight:600;color:var(--text-muted);transition:var(--transition);position:relative;}
.mob-nav-item.active{color:var(--primary);}
.mob-nav-item span:first-child{font-size:22px;}

/* ===== HAMBURGER DRAWER ===== */
.drawer-overlay{position:fixed;inset:0;background:rgba(0,0,0,0.5);z-index:1001;display:none;backdrop-filter:blur(4px);}
.drawer-overlay.open{display:block;}
.drawer{position:fixed;left:-320px;top:0;bottom:0;width:300px;background:var(--card-bg);z-index:1002;transition:left 0.3s ease;overflow-y:auto;padding:20px;}
.drawer.open{left:0;}
.drawer-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:24px;padding-bottom:16px;border-bottom:1px solid var(--border);}
.drawer-close{font-size:24px;color:var(--text);cursor:pointer;}
.drawer-menu a{display:flex;align-items:center;gap:12px;padding:12px 4px;border-bottom:1px solid var(--border);font-size:15px;font-weight:500;color:var(--text);transition:var(--transition);}
.drawer-menu a:hover{color:var(--primary);padding-left:10px;}

/* ===== HERO ===== */
#hero{margin-top:110px;padding:0 0 30px;}
.hero-slider{position:relative;border-radius:var(--radius-lg);overflow:hidden;max-height:420px;}
.slide{display:none;position:relative;}
.slide.active{display:block;animation:fadeSlide 0.6s ease;}
@keyframes fadeSlide{from{opacity:0;transform:scale(1.03);}to{opacity:1;transform:scale(1);}}
.slide-inner{display:flex;align-items:center;min-height:380px;padding:40px 60px;position:relative;overflow:hidden;}
.slide-1{background:linear-gradient(135deg,#667eea 0%,#764ba2 100%);}
.slide-2{background:linear-gradient(135deg,#f093fb 0%,#f5576c 100%);}
.slide-3{background:linear-gradient(135deg,#4facfe 0%,#00f2fe 100%);}
.slide-4{background:linear-gradient(135deg,#43e97b 0%,#38f9d7 100%);}
.slide-content{z-index:2;max-width:55%;}
.slide-tag{display:inline-block;padding:4px 14px;background:rgba(255,255,255,0.25);backdrop-filter:blur(10px);border-radius:50px;font-size:12px;font-weight:600;color:#fff;margin-bottom:12px;}
.slide-title{font-size:38px;font-weight:900;color:#fff;line-height:1.2;margin-bottom:8px;}
.slide-sub{font-size:16px;color:rgba(255,255,255,0.85);margin-bottom:20px;}
.slide-cta{background:#fff;color:var(--primary);padding:12px 28px;border-radius:50px;font-weight:700;font-size:15px;display:inline-flex;align-items:center;gap:8px;transition:var(--transition);}
.slide-cta:hover{transform:scale(1.05);box-shadow:0 8px 25px rgba(0,0,0,0.2);}
.slide-image{position:absolute;right:-20px;bottom:0;height:100%;width:50%;display:flex;align-items:flex-end;justify-content:center;font-size:200px;line-height:1;}
.slide-dots{position:absolute;bottom:16px;left:50%;transform:translateX(-50%);display:flex;gap:8px;z-index:10;}
.dot{width:8px;height:8px;border-radius:50%;background:rgba(255,255,255,0.5);cursor:pointer;transition:var(--transition);}
.dot.active{width:24px;border-radius:4px;background:#fff;}
.slide-arrow{position:absolute;top:50%;transform:translateY(-50%);z-index:10;background:rgba(255,255,255,0.25);backdrop-filter:blur(10px);border:none;color:#fff;width:40px;height:40px;border-radius:50%;font-size:18px;cursor:pointer;transition:var(--transition);}
.slide-arrow:hover{background:rgba(255,255,255,0.4);}
.slide-prev{left:16px;}
.slide-next{right:16px;}

/* Flash Sale Timer */
.flash-sale-bar{background:var(--gradient);color:#fff;padding:12px 24px;border-radius:var(--radius);margin-top:16px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px;}
.flash-left{display:flex;align-items:center;gap:12px;}
.flash-title{font-size:18px;font-weight:800;}
.flash-sub{font-size:13px;opacity:0.85;}
.timer-boxes{display:flex;align-items:center;gap:8px;}
.timer-box{background:rgba(255,255,255,0.2);backdrop-filter:blur(10px);border-radius:8px;padding:6px 10px;min-width:52px;text-align:center;}
.timer-num{font-size:22px;font-weight:800;line-height:1;}
.timer-lbl{font-size:9px;font-weight:600;opacity:0.8;}
.timer-sep{font-size:20px;font-weight:800;opacity:0.7;}

/* Quick Category Icons */
.quick-cats{display:flex;gap:12px;overflow-x:auto;padding:20px 0 8px;scrollbar-width:none;margin-top:20px;}
.quick-cats::-webkit-scrollbar{display:none;}
.quick-cat{display:flex;flex-direction:column;align-items:center;gap:6px;min-width:72px;cursor:pointer;}
.quick-cat-icon{width:60px;height:60px;border-radius:50%;background:var(--card-bg);box-shadow:var(--shadow);display:flex;align-items:center;justify-content:center;font-size:26px;transition:var(--transition);}
.quick-cat:hover .quick-cat-icon{background:var(--gradient);transform:translateY(-4px);box-shadow:var(--shadow-hover);}
.quick-cat-label{font-size:11px;font-weight:600;color:var(--text-muted);text-align:center;white-space:nowrap;}

/* ===== SECTION WRAP ===== */
.section{padding:32px 0;}
.section-head{display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:24px;}
.view-all{font-size:13px;font-weight:600;color:var(--primary);display:flex;align-items:center;gap:4px;}
.view-all:hover{gap:8px;}

/* ===== PRODUCT CARD ===== */
.products-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:20px;}
.product-card{background:var(--card-bg);border-radius:var(--radius);overflow:hidden;box-shadow:var(--shadow);transition:var(--transition);position:relative;cursor:pointer;}
.product-card:hover{transform:translateY(-8px);box-shadow:var(--shadow-lg);}
.product-img-wrap{position:relative;overflow:hidden;aspect-ratio:1;background:var(--off-white);}
.product-img{width:100%;height:100%;object-fit:cover;transition:transform 0.5s ease;font-size:80px;display:flex;align-items:center;justify-content:center;}
.product-card:hover .product-img{transform:scale(1.08);}
.product-emoji{font-size:90px;display:flex;align-items:center;justify-content:center;width:100%;height:200px;background:linear-gradient(135deg,var(--off-white) 0%,var(--light-gray) 100%);}
.product-badge{position:absolute;top:10px;left:10px;padding:3px 10px;border-radius:50px;font-size:10px;font-weight:700;}
.badge-sale{background:var(--gradient);color:#fff;}
.badge-new{background:var(--gradient-blue);color:#fff;}
.badge-hot{background:var(--gradient-gold);color:#fff;}
.badge-sold{background:rgba(255,71,87,0.1);color:var(--primary);border:1px solid var(--primary);}
.wishlist-btn{position:absolute;top:10px;right:10px;width:34px;height:34px;border-radius:50%;background:var(--card-bg);box-shadow:var(--shadow);display:flex;align-items:center;justify-content:center;font-size:16px;transition:var(--transition);border:none;cursor:pointer;}
.wishlist-btn:hover,.wishlist-btn.active{background:var(--primary);color:#fff;transform:scale(1.1);}
.product-info{padding:14px;}
.product-brand{font-size:11px;font-weight:600;color:var(--accent);text-transform:uppercase;letter-spacing:0.5px;}
.product-name{font-size:14px;font-weight:600;color:var(--text);margin:4px 0;overflow:hidden;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;}
.product-rating{display:flex;align-items:center;gap:6px;margin:6px 0;}
.rating-val{font-size:12px;font-weight:700;background:var(--success);color:#fff;padding:1px 6px;border-radius:4px;}
.rating-count{font-size:11px;color:var(--text-muted);}
.product-price{display:flex;align-items:baseline;gap:8px;flex-wrap:wrap;}
.price-current{font-size:18px;font-weight:800;color:var(--text);}
.price-original{font-size:13px;color:var(--text-muted);text-decoration:line-through;}
.price-discount{font-size:12px;font-weight:700;color:var(--primary);}
.delivery-info{font-size:11px;color:var(--success);font-weight:600;margin-top:6px;}
.stock-warn{font-size:11px;color:var(--primary);font-weight:600;margin-top:2px;}
.product-actions{display:flex;gap:8px;margin-top:12px;}
.btn-cart{flex:1;padding:8px;background:var(--off-white);border:1px solid var(--border);border-radius:50px;font-size:12px;font-weight:600;color:var(--text);transition:var(--transition);}
.btn-cart:hover{background:var(--gradient);color:#fff;border-color:transparent;}
.btn-buy{flex:1;padding:8px;background:var(--gradient);color:#fff;border-radius:50px;font-size:12px;font-weight:600;transition:var(--transition);}
.btn-buy:hover{opacity:0.9;transform:scale(1.02);}

/* Carousel */
.carousel-wrap{position:relative;}
.carousel{display:flex;gap:16px;overflow-x:auto;scroll-snap-type:x mandatory;scrollbar-width:none;padding-bottom:8px;}
.carousel::-webkit-scrollbar{display:none;}
.carousel .product-card{min-width:200px;scroll-snap-align:start;}
.carousel-btn{position:absolute;top:50%;transform:translateY(-50%);z-index:10;width:36px;height:36px;border-radius:50%;background:var(--card-bg);box-shadow:var(--shadow-lg);border:1px solid var(--border);font-size:16px;cursor:pointer;transition:var(--transition);color:var(--text);}
.carousel-btn:hover{background:var(--gradient);color:#fff;border-color:transparent;}
.carousel-prev{left:-18px;}
.carousel-next{right:-18px;}

/* ===== CATEGORIES SECTION ===== */
.cat-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:16px;}
.cat-card{background:var(--card-bg);border-radius:var(--radius);padding:20px 12px;text-align:center;box-shadow:var(--shadow);transition:var(--transition);cursor:pointer;border:2px solid transparent;}
.cat-card:hover{transform:translateY(-6px);box-shadow:var(--shadow-lg);border-color:var(--primary);}
.cat-emoji{font-size:36px;margin-bottom:8px;}
.cat-name{font-size:13px;font-weight:700;color:var(--text);}
.cat-count{font-size:11px;color:var(--text-muted);margin-top:2px;}

/* ===== BANNER STRIPS ===== */
.banner-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:16px;}
.banner-card{border-radius:var(--radius);padding:24px;display:flex;align-items:center;justify-content:space-between;overflow:hidden;position:relative;cursor:pointer;transition:var(--transition);}
.banner-card:hover{transform:scale(1.02);box-shadow:var(--shadow-lg);}
.banner-b1{background:linear-gradient(135deg,#ee0979 0%,#ff6a00 100%);}
.banner-b2{background:linear-gradient(135deg,#0052d4 0%,#65c7f7 50%,#9cecfb 100%);}
.banner-b3{background:linear-gradient(135deg,#11998e 0%,#38ef7d 100%);}
.banner-text{color:#fff;z-index:2;}
.banner-tag{font-size:11px;font-weight:600;opacity:0.85;margin-bottom:4px;}
.banner-title{font-size:20px;font-weight:800;line-height:1.2;margin-bottom:6px;}
.banner-cta{font-size:13px;font-weight:700;background:rgba(255,255,255,0.25);padding:5px 14px;border-radius:50px;display:inline-block;transition:var(--transition);}
.banner-cta:hover{background:rgba(255,255,255,0.4);}
.banner-emoji{font-size:70px;opacity:0.4;position:absolute;right:16px;bottom:-10px;}

/* ===== PRODUCT MODAL / DETAIL ===== */
.modal-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.6);z-index:2000;backdrop-filter:blur(8px);padding:20px;overflow-y:auto;}
.modal-overlay.open{display:flex;align-items:flex-start;justify-content:center;}
.modal{background:var(--card-bg);border-radius:var(--radius-lg);max-width:900px;width:100%;margin:auto;animation:modalIn 0.3s ease;}
@keyframes modalIn{from{opacity:0;transform:scale(0.95) translateY(20px);}to{opacity
