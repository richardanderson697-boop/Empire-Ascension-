<!DOCTYPE html>
<html>
<head>
    <title>Empire Ascension - 5x EBITDA Model</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #0a0a1a, #1a1a2e, #16213e);
            color: white;
            margin: 0;
            padding: 80px 20px 20px;
            min-height: 100vh;
        }
        .topbar { 
            position: fixed; top: 0; left: 0; right: 0; 
            background: rgba(0,0,0,0.8); 
            display: flex; justify-content: space-between; align-items: center; 
            padding: 15px 15px; font-weight: 600; z-index: 1000; 
            border-bottom: 1px solid rgba(0,255,255,0.2);
            font-size: 13px;
        }
        .card { 
            background: rgba(255,255,255,0.1); 
            padding: 20px; margin: 20px 0; border-radius: 16px; 
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
            border: 1px solid rgba(0,255,255,0.1);
            position: relative;
            z-index: 10;
        }
        .positive { color: #00ff88; }
        .negative { color: #ff4757; }
        .warning { color: #ffa502; }
        button { 
            width: 100%; padding: 12px; border: none; border-radius: 10px; 
            font-size: 15px; font-weight: 600; margin: 6px 0; cursor: pointer;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
            transition: all 0.2s ease;
            position: relative;
            z-index: 100;
        }
        button:hover { transform: translateY(-1px); }
        button:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }
        .green { background: linear-gradient(135deg, #00ff88, #00cc70); color: white; }
        .blue { background: linear-gradient(135deg, #00a8ff, #0097e6); color: white; }
        .ad-button { 
            background: linear-gradient(135deg, #ff6b35, #f7931e); 
            color: white; width: auto; padding: 8px 16px; 
            font-size: 12px; margin-left: 10px; display: inline-block;
        }
        .perk-indicator {
            background: rgba(0,255,136,0.2); 
            border: 1px solid rgba(0,255,136,0.4);
            padding: 4px 8px; border-radius: 6px; 
            font-size: 12px; margin: 5px 0;
        }
        .progress { 
            background: rgba(255,255,255,0.2); border-radius: 10px; 
            overflow: hidden; height: 14px; margin: 8px 0; 
        }
        .progress-bar { 
            height: 100%; background: linear-gradient(90deg, #00ff88, #00cc70); 
            transition: width 0.5s ease;
        }
        input[type="range"] { 
            width: 100%; margin: 8px 0; 
            background: rgba(255,255,255,0.2);
            height: 6px; border-radius: 3px;
        }
        #newsTicker { max-height: 150px; overflow-y: auto; }
        #newsFeed { list-style: none; padding: 0; margin: 0; font-size: 0.9em; }
        #newsFeed li { 
            padding: 6px 0; border-bottom: 1px solid rgba(0,255,255,0.1);
        }
        h1 { 
            text-align: center; font-size: 2.8em; margin: 20px 0; 
            background: linear-gradient(45deg, #00ff88, #00a8ff);
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        h3 { margin-top: 0; color: #00ff88; }
        .valuation-info {
            font-size: 0.8em;
            color: #aaa;
            margin-top: 5px;
        }
    </style>
</head>
<body>
    <div class="topbar">
        <div>Month <span id="currentMonth">1</span></div>
        <div>Balance: <span id="balance">$10M</span></div>
        <div>Cash Flow: <span id="totalCashFlow" class="negative">-$2.3M</span></div>
        <div>Credit: <span id="creditScore">650</span></div>
        <div>Debt: <span id="debtAmount">$0M</span></div>
    </div>

    <h1>Empire Ascension</h1>

    <div class="card" id="newsTicker">
        <h3>Market News</h3>
        <ul id="newsFeed"></ul>
    </div>

    <div class="card">
        <h3>Business Lending</h3>
        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin: 15px 0;">
            <div style="background: rgba(255,255,255,0.05); padding: 10px; border-radius: 8px; text-align: center;">
                <div>Portfolio Value</div>
                <div id="portfolioValue" style="font-size: 1.2em; font-weight: 600;">$0M</div>
                <div class="valuation-info">5x EBITDA</div>
            </div>
            <div style="background: rgba(255,255,255,0.05); padding: 10px; border-radius: 8px; text-align: center;">
                <div>Interest Rate</div>
                <div id="interestRate" style="font-size: 1.2em; font-weight: 600;">8.0%</div>
                <div class="valuation-info">Risk-based</div>
            </div>
        </div>
        <p>Loan Amount: <span id="loanAmountText">$10M</span></p>
        <input type="range" min="5" max="100" value="10" id="loanAmount" step="5">
        <button id="loanBtn" class="blue">Request Loan</button>
        <div id="loanInfo" style="margin-top: 10px; font-size: 0.9em; color: #ffa502;">Need 2+ months operating history</div>
    </div>

    <div class="card">
        <h3>Restaurant Chain</h3>
        <p>Locations: <span id="locations">250</span></p>
        <p>Customer Satisfaction: <span id="satisfaction">68%</span></p>
        <div class="progress"><div id="satisfactionBar" class="progress-bar" style="width: 68%"></div></div>
        <p>Monthly Revenue: <span class="negative" id="revenue">-$2.3M</span></p>
        <p>Market Share: <span id="marketShare">12%</span></p>
        <div class="valuation-info">Current valuation: <span id="restaurantValuation">$0M</span> (Revenue × 12 × 0.75 EBITDA × 5x multiple)</div>
        
        <label>Pricing Strategy:</label>
        <input type="range" min="0" max="100" value="50" id="pricing">
        <label>Marketing Investment:</label>
        <input type="range" min="0" max="100" value="30" id="marketing">
        
        <button class="green" id="strategyBtn">Apply Strategy</button>
    </div>

    <div class="card" id="energySection" style="display:none;">
        <h3>Green Energy Solutions</h3>
        <p>Facilities: <span id="energyFacilities">25</span></p>
        <p>Monthly Revenue: <span class="positive" id="energyRevenue">$15M</span></p>
        <div class="valuation-info">Current valuation: <span id="energyValuation">$702M</span> (Revenue × 12 × 0.78 EBITDA × 5x multiple)</div>
        
        <label>Grid Expansion:</label>
        <input type="range" min="0" max="100" value="50" id="energyExpansion">
        <label>Technology Upgrade:</label>
        <input type="range" min="0" max="100" value="30" id="energyTech">
        
        <button class="green" id="energyStrategyBtn">Apply Energy Strategy</button>
    </div>

    <div class="card" id="healthcareSection" style="display:none;">
        <h3>Healthcare Network</h3>
        <p>Facilities: <span id="healthcareFacilities">45</span></p>
        <p>Monthly Revenue: <span class="positive" id="healthcareRevenue">$25M</span></p>
        <div class="valuation-info">Current valuation: <span id="healthcareValuation">$1080M</span> (Revenue × 12 × 0.72 EBITDA × 5x multiple)</div>
        
        <label>Network Expansion:</label>
        <input type="range" min="0" max="100" value="50" id="healthcareExpansion">
        <label>Technology Investment:</label>
        <input type="range" min="0" max="100" value="30" id="healthcareTech">
        
        <button class="green" id="healthcareStrategyBtn">Apply Healthcare Strategy</button>
    </div>

    <div class="card" id="biomedSection" style="display:none;">
        <h3>BioMed Research</h3>
        <p>Research Projects: <span id="biomedProjects">8</span></p>
        <p>Monthly Revenue: <span class="positive" id="biomedRevenue">$8M</span></p>
        <div class="valuation-info">Current valuation: <span id="biomedValuation">$384M</span> (Revenue × 12 × 0.80 EBITDA × 5x multiple)</div>
        
        <label>Research Investment:</label>
        <input type="range" min="0" max="100" value="50" id="biomedResearch">
        <label>Clinical Trials:</label>
        <input type="range" min="0" max="100" value="30" id="biomedTrials">
        
        <button class="green" id="biomedStrategyBtn">Apply Research Strategy</button>
    </div>

    <div class="card" id="manufacturingSection" style="display:none;">
        <h3>SteelCore Manufacturing</h3>
        <p>Facilities: <span id="manufacturingFacilities">12</span></p>
        <p>Monthly Revenue: <span class="positive" id="manufacturingRevenue">$3.2M</span></p>
        <div class="valuation-info">Current valuation: <span id="manufacturingValuation">$134.4M</span> (Revenue × 12 × 0.70 EBITDA × 5x multiple)</div>
        
        <label>Facility Expansion:</label>
        <input type="range" min="0" max="100" value="50" id="manufacturingExpansion">
        <label>Quality Investment:</label>
        <input type="range" min="0" max="100" value="30" id="manufacturingQuality">
        
        <button class="green" id="manufacturingStrategyBtn">Apply Manufacturing Strategy</button>
    </div>

    <div class="card" id="techSection" style="display:none;">
        <h3>TechFlow Solutions</h3>
        <p>Active Users: <span id="techUsers">25,000</span></p>
        <p>Monthly Revenue: <span class="positive" id="techRevenue">$12M</span></p>
        <div class="valuation-info">Current valuation: <span id="techValuation">$612M</span> (Revenue × 12 × 0.85 EBITDA × 5x multiple)</div>
        
        <label>R&D Investment:</label>
        <input type="range" min="0" max="100" value="50" id="techDev">
        <label>Marketing Spend:</label>
        <input type="range" min="0" max="100" value="30" id="techMarketing">
        
        <button class="green" id="techStrategyBtn">Apply Tech Strategy</button>
    </div>

    <div class="card">
        <h3>Available Acquisitions</h3>
        <div id="techCard">
            <p><strong>TechFlow Solutions - $428M</strong></p>
            <p>SaaS platform, 25K users, $12M/month revenue</p>
            <div class="valuation-info">Fair value: $612M (12M × 12 × 0.85 × 5x) - 30% discount</div>
            <button class="green" id="techBtn">Acquire Tech Company</button>
            <button class="ad-button" id="techAdBtn">Watch Ad for Discount</button>
        </div>
        <div id="futureDeals"></div>
    </div>

    <div class="card">
        <h3>Monthly Progress</h3>
        <button class="green" id="advanceBtn">Advance to Next Month</button>
        <button class="ad-button" id="monthlyAdBtn">Watch Ad for Business Boost</button>
        <div id="boostStatus"></div>
        <p id="debug">System ready - Turn restaurant profitable to qualify for loans</p>
    </div>

<script>
var game = {
    balance: 10, 
    month: 1,
    debt: 0,
    debtPayment: 0,
    creditScore: 650,
    creditHistory: {
        missedPayments: 0,
        onTimePayments: 0,
        monthsWithPositiveCashFlow: 0,
        totalMonthsTracked: 0
    },
    restaurant: { 
        satisfaction: 68, 
        revenue: -2.3, 
        marketShare: 12, 
        brandStrength: 50 
    },
    tech: { 
        owned: false, 
        revenue: 12, 
        users: 25000
    },
    manufacturing: {
        owned: false,
        revenue: 3.2,
        facilities: 12
    },
    biomedic: {
        owned: false,
        revenue: 8,
        projects: 8
    },
    energy: {
        owned: false,
        revenue: 15,
        facilities: 25
    },
    healthcare: {
        owned: false,
        revenue: 25,
        facilities: 45
    },
    perks: {
        loanBonus: false,
        techDiscount: false,
        businessBoost: 0,
        dealDiscounts: {}
    },
    deals: [
        {name: 'SteelCore Manufacturing', cost: 109, revenue: 3.2, unlockMonth: 2, ebitdaMargin: 0.70}, // 70% of 156M fair value
        {name: 'BioMed Research', cost: 336, revenue: 8, unlockMonth: 6, ebitdaMargin: 0.80}, // 70% of 480M fair value
        {name: 'Green Energy Solutions', cost: 630, revenue: 15, unlockMonth: 12, ebitdaMargin: 0.78}, // 70% of 900M fair value
        {name: 'Healthcare Network', cost: 756, revenue: 25, unlockMonth: 18, ebitdaMargin: 0.72} // 70% of 1080M fair value
    ],
    availableDeals: []
};

// Utility functions
function log(msg) {
    var feed = document.getElementById('newsFeed');
    if (feed) {
        var li = document.createElement('li');
        li.innerHTML = "<strong>[Month " + game.month + "]</strong> " + msg;
        feed.insertBefore(li, feed.firstChild);
        while (feed.children.length > 6) {
            feed.removeChild(feed.lastElementChild);
        }
    }
}

function setText(id, text) {
    var el = document.getElementById(id);
    if (el) el.textContent = text;
}

function setHTML(id, html) {
    var el = document.getElementById(id);
    if (el) el.innerHTML = html;
}

// 5x EBITDA valuation functions
function calculateBusinessValuation(monthlyRevenue, ebitdaMargin) {
    if (monthlyRevenue <= 0) return 0;
    var annualRevenue = monthlyRevenue * 12;
    var ebitda = annualRevenue * ebitdaMargin;
    return ebitda * 5; // 5x EBITDA multiple
}

function getRestaurantValuation() {
    return calculateBusinessValuation(game.restaurant.revenue, 0.75);
}

function getTechValuation() {
    return game.tech.owned ? calculateBusinessValuation(game.tech.revenue, 0.85) : 0;
}

function getManufacturingValuation() {
    return game.manufacturing.owned ? calculateBusinessValuation(game.manufacturing.revenue, 0.70) : 0;
}

function getBiomedValuation() {
    return game.biomedic.owned ? calculateBusinessValuation(game.biomedic.revenue, 0.80) : 0;
}

function getEnergyValuation() {
    return game.energy.owned ? calculateBusinessValuation(game.energy.revenue, 0.78) : 0;
}

function getHealthcareValuation() {
    return game.healthcare.owned ? calculateBusinessValuation(game.healthcare.revenue, 0.72) : 0;
}

function getTotalPortfolioValue() {
    return getRestaurantValuation() + getTechValuation() + getManufacturingValuation() + 
           getBiomedValuation() + getEnergyValuation() + getHealthcareValuation();
}

// Business calculations
function calculateRevenue() {
    var satisfaction = Math.max(0, Math.min(100, game.restaurant.satisfaction)) / 100;
    var market = 1 + (game.restaurant.marketShare / 100);
    var brand = 1 + ((game.restaurant.brandStrength - 50) / 200);
    var gross = 250 * 80 * satisfaction * market * brand;
    var revenue = (gross - 250 * 65) / 1000;
    return game.perks.businessBoost > 0 ? revenue * 1.1 : revenue;
}

function getTotalCashFlow() {
    var total = -game.debtPayment;
    game.restaurant.revenue = calculateRevenue();
    total += game.restaurant.revenue;
    
    if (game.tech.owned) {
        var techRev = game.perks.businessBoost > 0 ? game.tech.revenue * 1.1 : game.tech.revenue;
        total += techRev;
    }
    if (game.manufacturing.owned) {
        var mfgRev = game.perks.businessBoost > 0 ? game.manufacturing.revenue * 1.1 : game.manufacturing.revenue;
        total += mfgRev;
    }
    if (game.biomedic.owned) {
        var bioRev = game.perks.businessBoost > 0 ? game.biomedic.revenue * 1.1 : game.biomedic.revenue;
        total += bioRev;
    }
    if (game.energy.owned) {
        var energyRev = game.perks.businessBoost > 0 ? game.energy.revenue * 1.1 : game.energy.revenue;
        total += energyRev;
    }
    if (game.healthcare.owned) {
        var healthRev = game.perks.businessBoost > 0 ? game.healthcare.revenue * 1.1 : game.healthcare.revenue;
        total += healthRev;
    }
    
    return total;
}

// Core game functions
function requestLoan() {
    var amount = parseInt(document.getElementById('loanAmount').value);
    
    if (game.debt > 0) {
        log("Loan denied: Outstanding debt exists");
        return;
    }
    
    if (game.creditHistory.totalMonthsTracked < 2) {
        log("Loan denied: Need " + (2 - game.creditHistory.totalMonthsTracked) + " more months operating history");
        return;
    }
    
    var monthlyCashFlow = getTotalCashFlow();
    if (monthlyCashFlow <= 0) {
        log("Loan denied: Need positive cash flow");
        return;
    }
    
    var maxLoan = (monthlyCashFlow * 0.7) / 0.05;
    if (amount > maxLoan) {
        log("Loan denied: Max available $" + maxLoan.toFixed(1) + "M based on cash flow");
        return;
    }
    
    var minCredit = 600;
    if (amount >= 30) minCredit = 650;
    if (amount >= 60) minCredit = 700;
    if (amount >= 90) minCredit = 750;
    
    if (game.creditScore < minCredit) {
        log("Loan denied: Credit score " + game.creditScore + " too low (need " + minCredit + "+)");
        return;
    }
    
    var baseRate = 0.06;
    var premium = 0;
    if (game.creditScore < 600) premium = 0.04;
    else if (game.creditScore < 650) premium = 0.03;
    else if (game.creditScore < 700) premium = 0.02;
    else if (game.creditScore < 750) premium = 0.01;
    
    var rate = baseRate + premium;
    if (game.perks.loanBonus) {
        rate *= 0.5;
        game.perks.loanBonus = false;
        log("AD BONUS: 50% rate reduction applied!");
    }
    
    game.balance += amount;
    game.debt = amount;
    game.debtPayment = amount * rate;
    log("Loan approved: $" + amount + "M at " + (rate * 100).toFixed(1) + "%");
    updateAll();
}

function applyStrategy() {
    var pricing = parseInt(document.getElementById('pricing').value);
    var marketing = parseInt(document.getElementById('marketing').value);
    var changes = [];
    
    game.restaurant.satisfaction = 68;
    game.restaurant.brandStrength = 50;
    
    if (pricing >= 75) {
        game.restaurant.satisfaction = Math.max(30, game.restaurant.satisfaction - 18);
        game.restaurant.brandStrength = Math.min(100, game.restaurant.brandStrength + 12);
        changes.push("Premium pricing: -18% satisfaction, +12 brand");
    } else if (pricing <= 25) {
        game.restaurant.satisfaction = Math.min(100, game.restaurant.satisfaction + 15);
        changes.push("Value pricing: +15% satisfaction");
    }
    
    if (marketing >= 80 && game.balance >= 2.8) {
        game.restaurant.satisfaction = Math.min(100, game.restaurant.satisfaction + 12);
        game.restaurant.marketShare = Math.min(30, game.restaurant.marketShare + 3);
        game.balance -= 2.8;
        changes.push("Heavy marketing: +12% satisfaction, +3% market share");
    } else if (marketing >= 60 && game.balance >= 1.5) {
        game.restaurant.satisfaction = Math.min(100, game.restaurant.satisfaction + 6);
        game.restaurant.marketShare = Math.min(30, game.restaurant.marketShare + 1.5);
        game.balance -= 1.5;
        changes.push("Moderate marketing: +6% satisfaction, +1.5% market share");
    }
    
    setHTML('debug', changes.join('<br>') || "Strategy applied");
    updateAll();
}

function applyEnergyStrategy() {
    if (!game.energy.owned) return;
    
    var expansion = parseInt(document.getElementById('energyExpansion').value);
    var tech = parseInt(document.getElementById('energyTech').value);
    var changes = [];
    
    if (expansion >= 70 && game.balance >= 5.0) {
        game.energy.facilities += 8;
        game.energy.revenue = Math.min(40, game.energy.revenue + 4.0);
        game.balance -= 5.0;
        changes.push("Grid expansion: +8 facilities, +$4.0M revenue");
    } else if (expansion >= 50 && game.balance >= 3.0) {
        game.energy.facilities += 4;
        game.energy.revenue = Math.min(40, game.energy.revenue + 2.0);
        game.balance -= 3.0;
        changes.push("Facility expansion: +4 facilities, +$2.0M revenue");
    }
    
    if (tech >= 70 && game.balance >= 4.5) {
        game.energy.revenue = Math.min(40, game.energy.revenue + 3.5);
        game.balance -= 4.5;
        changes.push("Tech upgrade: +$3.5M efficiency gains");
    }
    
    setHTML('debug', changes.join('<br>
