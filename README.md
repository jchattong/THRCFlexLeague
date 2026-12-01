[index.html](https://github.com/user-attachments/files/35649319/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tustin Hills Tennis Ladders 2027 — Winter Registration</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f4f7f5;
      color: #18221d;
    }
    .court-gradient {
      background: linear-gradient(135deg, #134e35 0%, #1d6b4a 60%, #27835c 100%);
    }
    .radio-card input:checked + div,
    .checkbox-card input:checked + div {
      border-color: #1a6646;
      background-color: #eff8f3;
      box-shadow: 0 0 0 1px #1a6646;
    }
    .radio-card input:checked + div .check-indicator,
    .checkbox-card input:checked + div .check-indicator {
      background-color: #1a6646;
      border-color: #1a6646;
      color: white;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Top Navigation Bar -->
  <header class="bg-white border-b border-emerald-950/10 sticky top-0 z-30">
    <div class="max-w-3xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <div class="w-9 h-9 rounded-lg court-gradient flex items-center justify-center text-white shadow-sm">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <circle cx="12" cy="12" r="9" />
            <path d="M5.6 5.6c3.5 3.5 3.5 9.3 0 12.8" />
            <path d="M18.4 5.6c-3.5 3.5-3.5 9.3 0 12.8" />
          </svg>
        </div>
        <div>
          <span class="font-bold text-sm sm:text-base tracking-tight text-emerald-950 block leading-tight">Tustin Hills Tennis Ladders</span>
          <span class="text-[11px] font-medium text-emerald-700 uppercase tracking-wider block">Winter 2027 • Jan – Feb – March</span>
        </div>
      </div>

      <button type="button" id="openRosterBtn" class="inline-flex items-center gap-2 text-xs sm:text-sm font-semibold px-3.5 py-2 rounded-lg border border-emerald-900/15 bg-emerald-50/70 text-emerald-900 hover:bg-emerald-100/80 transition">
        <svg class="w-4 h-4 text-emerald-700" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
        </svg>
        <span>Local Preview</span>
        <span id="rosterCountBadge" class="bg-emerald-700 text-white text-[11px] font-bold px-1.5 py-0.5 rounded-full">0</span>
      </button>
    </div>
  </header>

  <main class="flex-1 max-w-3xl w-full mx-auto px-4 sm:px-6 py-8">

    <!-- Hero Banner -->
    <div class="court-gradient rounded-2xl p-6 sm:p-8 text-white shadow-md mb-6 relative overflow-hidden">
      <div class="relative z-10">
        <div class="inline-flex items-center gap-2 bg-white/15 backdrop-blur-xs text-emerald-50 text-xs font-semibold px-3 py-1 rounded-full mb-3">
          <span class="w-2 h-2 rounded-full bg-lime-300"></span>
          Tustin Hills Racquet &amp; Pickleball Club
        </div>
        <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight mb-2">Winter 2027 Flex Tennis Ladder Sign-Up</h1>
        <p class="text-emerald-100 text-sm sm:text-base max-w-2xl leading-relaxed">
          Play one competitive match per week across January, February, and March 2027. Matchups and completion deadlines are set by Tim Pawsat; you and your opponent choose the exact day and time that works best.
        </p>
      </div>
      <!-- Decorative court lines -->
      <div class="hidden sm:block absolute -right-10 -bottom-10 w-52 h-52 rounded-full border-4 border-white/10 pointer-events-none"></div>
    </div>

    <!-- League Rules & Format Info Card -->
    <div class="bg-white rounded-2xl border border-emerald-950/10 p-5 sm:p-6 shadow-xs mb-6">
      <h2 class="text-sm font-bold uppercase tracking-wider text-emerald-800 mb-3 flex items-center gap-2">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
        </svg>
        League Format &amp; Rules
      </h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm text-gray-700">
        <div class="flex items-start gap-2.5 bg-gray-50 p-3 rounded-xl">
          <span class="text-emerald-700 font-bold">•</span>
          <span><strong>Pace:</strong> One match per week (Jan – Feb – March 2027).</span>
        </div>
        <div class="flex items-start gap-2.5 bg-gray-50 p-3 rounded-xl">
          <span class="text-emerald-700 font-bold">•</span>
          <span><strong>Groupings:</strong> Arranged by ability; minimum <strong>8 players</strong> (Singles) or <strong>8 pairs</strong> (Doubles) per group.</span>
        </div>
        <div class="flex items-start gap-2.5 bg-gray-50 p-3 rounded-xl">
          <span class="text-emerald-700 font-bold">•</span>
          <span><strong>Matchups &amp; Deadlines:</strong> Who you play and the "date to be played by" are set up by <strong>Tim Pawsat</strong>.</span>
        </div>
        <div class="flex items-start gap-2.5 bg-gray-50 p-3 rounded-xl">
          <span class="text-emerald-700 font-bold">•</span>
          <span><strong>Flex Scheduling:</strong> Exact match date and time are scheduled directly by players.</span>
        </div>
      </div>
    </div>

    <!-- Registration Form Container -->
    <form id="registrationForm" class="space-y-6" novalidate>

      <!-- Section 1: Player Contact Information -->
      <section class="bg-white rounded-2xl border border-emerald-950/10 p-5 sm:p-7 shadow-xs space-y-5">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-emerald-700">Step 1 of 4</span>
          <h2 class="text-lg font-bold text-gray-900">Player Information &amp; Contact Preference</h2>
          <p class="text-xs sm:text-sm text-gray-500 mt-0.5">Shared with your assigned ladder opponents so you can coordinate match times.</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div class="sm:col-span-2">
            <label for="fullName" class="block text-sm font-semibold text-gray-800 mb-1.5">Full Name <span class="text-red-600">*</span></label>
            <input type="text" id="fullName" name="fullName" required placeholder="e.g., Jordan Taylor"
              class="w-full rounded-xl border border-gray-300 px-3.5 py-2.5 text-sm focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20 outline-hidden transition" />
            <p class="error-msg text-xs text-red-600 mt-1 hidden">Please enter your full name.</p>
          </div>

          <div>
            <label for="email" class="block text-sm font-semibold text-gray-800 mb-1.5">Email Address <span class="text-red-600">*</span></label>
            <input type="email" id="email" name="email" required placeholder="jordan@example.com"
              class="w-full rounded-xl border border-gray-300 px-3.5 py-2.5 text-sm focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20 outline-hidden transition" />
            <p class="error-msg text-xs text-red-600 mt-1 hidden">Please enter a valid email address.</p>
          </div>

          <div>
            <label for="phone" class="block text-sm font-semibold text-gray-800 mb-1.5">Phone Number <span class="text-red-600">*</span></label>
            <input type="tel" id="phone" name="phone" required placeholder="(714) 555-0192"
              class="w-full rounded-xl border border-gray-300 px-3.5 py-2.5 text-sm focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20 outline-hidden transition" />
            <p class="error-msg text-xs text-red-600 mt-1 hidden">Please enter your phone number.</p>
          </div>
        </div>

        <div>
          <label class="block text-sm font-semibold text-gray-800 mb-2">Preferred Contact Method for Scheduling <span class="text-red-600">*</span></label>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <label class="radio-card cursor-pointer">
              <input type="radio" name="contactMethod" value="Text / SMS" class="sr-only" required />
              <div class="border border-gray-200 rounded-xl p-3.5 flex items-center justify-between hover:border-emerald-400 transition">
                <span class="text-sm font-semibold text-gray-800">Text / SMS</span>
                <span class="check-indicator w-5 h-5 rounded-full border border-gray-300 flex items-center justify-center text-xs">✓</span>
              </div>
            </label>
            <label class="radio-card cursor-pointer">
              <input type="radio" name="contactMethod" value="Phone Call" class="sr-only" />
              <div class="border border-gray-200 rounded-xl p-3.5 flex items-center justify-between hover:border-emerald-400 transition">
                <span class="text-sm font-semibold text-gray-800">Phone Call</span>
                <span class="check-indicator w-5 h-5 rounded-full border border-gray-300 flex items-center justify-center text-xs">✓</span>
              </div>
            </label>
            <label class="radio-card cursor-pointer">
              <input type="radio" name="contactMethod" value="Email" class="sr-only" />
              <div class="border border-gray-200 rounded-xl p-3.5 flex items-center justify-between hover:border-emerald-400 transition">
                <span class="text-sm font-semibold text-gray-800">Email</span>
                <span class="check-indicator w-5 h-5 rounded-full border border-gray-300 flex items-center justify-center text-xs">✓</span>
              </div>
            </label>
          </div>
          <p id="contactError" class="text-xs text-red-600 mt-1.5 hidden">Please select a preferred contact method.</p>
        </div>
      </section>

      <!-- Section 2: Club Membership & Court Fee -->
      <section class="bg-white rounded-2xl border border-emerald-950/10 p-5 sm:p-7 shadow-xs space-y-4">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-emerald-700">Step 2 of 4</span>
          <h2 class="text-lg font-bold text-gray-900">Tustin Hills Club Membership</h2>
          <p class="text-xs sm:text-sm text-gray-500 mt-0.5">Non-members are welcome to play during designated open court hours.</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
          <label class="radio-card cursor-pointer">
            <input type="radio" name="membership" value="Club Member ($FREE)" class="sr-only" required />
            <div class="border border-gray-200 rounded-xl p-4 h-full flex flex-col justify-between hover:border-emerald-400 transition">
              <div class="flex items-center justify-between mb-1">
                <span class="font-bold text-gray-900">Tustin Hills Member</span>
                <span class="bg-emerald-100 text-emerald-800 text-xs font-extrabold px-2.5 py-0.5 rounded-full">FREE</span>
              </div>
              <p class="text-xs text-gray-600">No league fee. Standard club court booking privileges apply.</p>
            </div>
          </label>

          <label class="radio-card cursor-pointer">
            <input type="radio" name="membership" value="Non-Member ($100 Fee)" class="sr-only" />
            <div class="border border-gray-200 rounded-xl p-4 h-full flex flex-col justify-between hover:border-emerald-400 transition">
              <div class="flex items-center justify-between mb-1">
                <span class="font-bold text-gray-900">Non-Member</span>
                <span class="bg-amber-100 text-amber-900 text-xs font-extrabold px-2.5 py-0.5 rounded-full">$100 Fee</span>
              </div>
              <p class="text-xs text-gray-600">Covers court usage for the 3-month Winter season.</p>
            </div>
          </label>
        </div>
        <p id="membershipError" class="text-xs text-red-600 hidden">Please select your club membership status.</p>

        <!-- Conditional Non-Member Hours Notice -->
        <div id="nonMemberNotice" class="hidden bg-amber-50 border border-amber-200 rounded-xl p-4 space-y-3">
          <div class="flex items-start gap-2.5">
            <svg class="w-5 h-5 text-amber-700 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
            <div class="text-xs sm:text-sm text-amber-950">
              <p class="font-bold mb-1">Non-Member League Fee ($100) &amp; Approved Match Windows</p>
              <p class="mb-2">Non-member matches at Tustin Hills Racquet &amp; Pickleball Club must be played during the following hours:</p>
              <ul class="list-disc pl-5 space-y-0.5 font-medium">
                <li><strong>Monday – Friday:</strong> 11:00 AM – 3:00 PM or after 7:00 PM</li>
                <li><strong>Saturday:</strong> After 11:00 AM</li>
                <li><strong>Sunday:</strong> Anytime</li>
              </ul>
            </div>
          </div>
          <label class="flex items-start gap-2.5 pt-2 border-t border-amber-200/80 cursor-pointer">
            <input type="checkbox" id="nonMemberAck" class="mt-0.5 rounded-sm border-amber-400 text-emerald-700 focus:ring-emerald-600" />
            <span class="text-xs font-semibold text-amber-950">I understand the $100 non-member fee applies and agree to schedule matches within the approved non-member hours above.</span>
          </label>
          <p id="nonMemberAckError" class="text-xs text-red-600 hidden">Please acknowledge the non-member fee and court hours to continue.</p>
        </div>
      </section>

      <!-- Section 3: Divisions & Doubles Partner -->
      <section class="bg-white rounded-2xl border border-emerald-950/10 p-5 sm:p-7 shadow-xs space-y-5">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-emerald-700">Step 3 of 4</span>
          <h2 class="text-lg font-bold text-gray-900">Division Selection</h2>
          <p class="text-xs sm:text-sm text-gray-500 mt-0.5">Select one or more divisions. Each group requires at least 8 singles players or 8 doubles pairs.</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <label class="checkbox-card cursor-pointer">
            <input type="checkbox" name="divisions" value="Men's Singles" class="sr-only division-checkbox" />
            <div class="border border-gray-200 rounded-xl p-3.5 flex items-center justify-between hover:border-emerald-400 transition">
              <div>
                <span class="font-bold text-sm text-gray-900 block">Men's Singles</span>
                <span class="text-xs text-gray-500">Min. 8 players per group</span>
              </div>
              <span class="check-indicator w-5 h-5 rounded-md border border-gray-300 flex items-center justify-center text-xs">✓</span>
            </div>
          </label>

          <label class="checkbox-card cursor-pointer">
            <input type="checkbox" name="divisions" value="Women's Singles" class="sr-only division-checkbox" />
            <div class="border border-gray-200 rounded-xl p-3.5 flex items-center justify-between hover:border-emerald-400 transition">
              <div>
                <span class="font-bold text-sm text-gray-900 block">Women's Singles</span>
                <span class="text-xs text-gray-500">Min. 8 players per group</span>
              </div>
              <span class="check-indicator w-5 h-5 rounded-md border border-gray-300 flex items-center justify-center text-xs">✓</span>
            </div>
          </label>

          <label class="checkbox-card cursor-pointer">
            <input type="checkbox" name="divisions" value="Men's Doubles" class="sr-only division-checkbox doubles-trigger" />
            <div class="border border-gray-200 rounded-xl p-3.5 flex items-center justify-between hover:border-emerald-400 transition">
              <div>
                <span class="font-bold text-sm text-gray-900 block">Men's Doubles</span>
                <span class="text-xs text-gray-500">Min. 8 pairs per group</span>
              </div>
              <span class="check-indicator w-5 h-5 rounded-md border border-gray-300 flex items-center justify-center text-xs">✓</span>
            </div>
          </label>

          <label class="checkbox-card cursor-pointer">
            <input type="checkbox" name="divisions" value="Women's Doubles" class="sr-only division-checkbox doubles-trigger" />
            <div class="border border-gray-200 rounded-xl p-3.5 flex items-center justify-between hover:border-emerald-400 transition">
              <div>
                <span class="font-bold text-sm text-gray-900 block">Women's Doubles</span>
                <span class="text-xs text-gray-500">Min. 8 pairs per group</span>
              </div>
              <span class="check-indicator w-5 h-5 rounded-md border border-gray-300 flex items-center justify-center text-xs">✓</span>
            </div>
          </label>
        </div>
        <p id="divisionError" class="text-xs text-red-600 hidden">Please select at least one division.</p>

        <!-- Conditional Doubles Partner Section -->
        <div id="doublesPartnerBox" class="hidden bg-emerald-50/70 border border-emerald-200 rounded-xl p-4 space-y-3.5">
          <h3 class="text-sm font-bold text-emerald-950">Doubles Partner Details</h3>
          <div class="space-y-2.5">
            <label class="flex items-center gap-2.5 cursor-pointer">
              <input type="radio" name="partnerOption" value="Need a partner" class="text-emerald-700 focus:ring-emerald-600" />
              <span class="text-sm font-medium text-gray-800">I need a partner — please pair me up with another player</span>
            </label>
            <label class="flex items-center gap-2.5 cursor-pointer">
              <input type="radio" name="partnerOption" value="Have a partner" class="text-emerald-700 focus:ring-emerald-600" />
              <span class="text-sm font-medium text-gray-800">I have a partner in mind</span>
            </label>
          </div>
          <p id="partnerOptionError" class="text-xs text-red-600 hidden">Please let us know if you need a partner or have one in mind.</p>

          <div id="partnerNameField" class="hidden pt-1 space-y-2">
            <label for="partnerName" class="block text-xs font-bold uppercase tracking-wider text-emerald-900">Partner's Full Name &amp; Contact Info</label>
            <input type="text" id="partnerName" name="partnerName" placeholder="e.g., Alex Morgan — (714) 555-0148"
              class="w-full rounded-xl border border-emerald-300 bg-white px-3.5 py-2 text-sm focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20 outline-hidden" />
            <div class="bg-white border border-emerald-200 rounded-lg p-2.5 text-xs text-emerald-900 flex items-start gap-2">
              <span class="font-bold text-emerald-700">Reminder:</span>
              <span>Please make sure to ask your partner to fill out and submit their own sign-up form as well!</span>
            </div>
            <p id="partnerNameError" class="text-xs text-red-600 hidden">Please enter your partner's name.</p>
          </div>
        </div>
      </section>

      <!-- Section 4: Self-Rated Skill Tier -->
      <section class="bg-white rounded-2xl border border-emerald-950/10 p-5 sm:p-7 shadow-xs space-y-5">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-emerald-700">Step 4 of 4</span>
          <h2 class="text-lg font-bold text-gray-900">Self-Rated Skill Tier</h2>
          <p class="text-xs sm:text-sm text-gray-500 mt-0.5">Used to organize balanced ladder groupings by ability.</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5">
          <label class="radio-card cursor-pointer">
            <input type="radio" name="skillTier" value="Beginner (NTRP 2.5 – 3.0)" class="sr-only" required />
            <div class="border border-gray-200 rounded-xl p-4 h-full flex flex-col justify-between hover:border-emerald-400 transition">
              <div>
                <div class="flex items-center justify-between mb-1">
                  <span class="font-bold text-gray-900">Beginner</span>
                  <span class="check-indicator w-5 h-5 rounded-full border border-gray-300 flex items-center justify-center text-xs">✓</span>
                </div>
                <span class="inline-block text-xs font-bold text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded-md mb-2">NTRP 2.5 – 3.0</span>
                <p class="text-xs text-gray-600 leading-relaxed">Developing stroke consistency, learning court positioning, and sustaining moderate rallies.</p>
              </div>
            </div>
          </label>

          <label class="radio-card cursor-pointer">
            <input type="radio" name="skillTier" value="Intermediate (NTRP 3.5 – 4.0)" class="sr-only" />
            <div class="border border-gray-200 rounded-xl p-4 h-full flex flex-col justify-between hover:border-emerald-400 transition">
              <div>
                <div class="flex items-center justify-between mb-1">
                  <span class="font-bold text-gray-900">Intermediate</span>
                  <span class="check-indicator w-5 h-5 rounded-full border border-gray-300 flex items-center justify-center text-xs">✓</span>
                </div>
                <span class="inline-block text-xs font-bold text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded-md mb-2">NTRP 3.5 – 4.0</span>
                <p class="text-xs text-gray-600 leading-relaxed">Dependable strokes with directional control, consistent serves, and active net play.</p>
              </div>
            </div>
          </label>

          <label class="radio-card cursor-pointer">
            <input type="radio" name="skillTier" value="Advanced (NTRP 4.5+)" class="sr-only" />
            <div class="border border-gray-200 rounded-xl p-4 h-full flex flex-col justify-between hover:border-emerald-400 transition">
              <div>
                <div class="flex items-center justify-between mb-1">
                  <span class="font-bold text-gray-900">Advanced</span>
                  <span class="check-indicator w-5 h-5 rounded-full border border-gray-300 flex items-center justify-center text-xs">✓</span>
                </div>
                <span class="inline-block text-xs font-bold text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded-md mb-2">NTRP 4.5+</span>
                <p class="text-xs text-gray-600 leading-relaxed">High pace and spin, strong point construction, and competitive tournament or league experience.</p>
              </div>
            </div>
          </label>
        </div>
        <p id="skillError" class="text-xs text-red-600 hidden">Please select your self-rated skill tier.</p>

        <div>
          <label for="notes" class="block text-sm font-semibold text-gray-800 mb-1.5">Optional Availability or Ladder Notes</label>
          <textarea id="notes" name="notes" rows="2" placeholder="e.g., Prefer weeknight matches after 6 PM or Sunday mornings..."
            class="w-full rounded-xl border border-gray-300 px-3.5 py-2.5 text-sm focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20 outline-hidden transition"></textarea>
        </div>
      </section>

      <!-- Submit Button -->
      <div class="pt-1">
        <button type="submit" id="submitBtn"
          class="w-full court-gradient hover:opacity-95 text-white font-bold py-4 px-6 rounded-2xl shadow-md transition flex items-center justify-center gap-2 text-base cursor-pointer">
          <span>Submit Winter 2027 Registration</span>
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
          </svg>
        </button>
        <p id="submitStatusMsg" class="text-center text-xs text-gray-500 mt-2.5">
          Tustin Hills Racquet &amp; Pickleball Club • Winter 2027 (Jan – Feb – March)
        </p>
      </div>
    </form>

    <!-- Confirmation Screen (Hidden until submit) -->
    <div id="confirmationCard" class="hidden bg-white rounded-2xl border border-emerald-950/10 p-6 sm:p-8 shadow-sm space-y-6">
      <div class="text-center space-y-2">
        <div class="w-14 h-14 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center mx-auto">
          <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
          </svg>
        </div>
        <span id="confirmBadge" class="inline-block text-xs font-bold uppercase tracking-wider bg-emerald-100 text-emerald-800 px-3 py-1 rounded-full">Registration Confirmed</span>
        <h2 class="text-2xl font-extrabold text-gray-900">You're on the Winter 2027 List!</h2>
        <p class="text-sm text-gray-600 max-w-md mx-auto">
          Tim Pawsat will group divisions by ability and send out your weekly matchups and play-by deadlines ahead of January 2027.
        </p>
      </div>

      <div id="summaryDetails" class="bg-gray-50 rounded-xl p-4 sm:p-5 border border-gray-200/80 text-sm space-y-2.5"></div>

      <div class="flex flex-col sm:flex-row gap-3">
        <button type="button" id="copySummaryBtn" class="flex-1 bg-emerald-700 hover:bg-emerald-800 text-white font-semibold py-2.5 px-4 rounded-xl text-sm transition cursor-pointer">
          Copy Confirmation Summary
        </button>
        <button type="button" id="registerAnotherBtn" class="flex-1 bg-white hover:bg-gray-50 text-gray-800 border border-gray-300 font-semibold py-2.5 px-4 rounded-xl text-sm transition cursor-pointer">
          Register Another Player
        </button>
      </div>
    </div>

  </main>

  <!-- Local Preview Modal -->
  <div id="rosterModal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-3xl w-full max-h-[85vh] flex flex-col shadow-xl overflow-hidden">
      <div class="px-6 py-4 border-b border-gray-200 flex items-center justify-between">
        <div>
          <h3 class="font-bold text-gray-900">Saved Submissions (This Browser)</h3>
          <p class="text-xs text-gray-500">Live submissions also go straight to your connected Google Sheet.</p>
        </div>
        <button type="button" id="closeRosterBtn" class="text-gray-400 hover:text-gray-700 p-1">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div id="rosterList" class="p-6 overflow-y-auto flex-1 space-y-3 text-sm"></div>
      <div class="px-6 py-4 border-t border-gray-200 bg-gray-50 flex flex-wrap items-center justify-between gap-3">
        <button type="button" id="clearRosterBtn" class="text-xs font-semibold text-red-600 hover:text-red-700">Clear Local Preview Data</button>
        <button type="button" id="exportCsvBtn" class="bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-bold px-4 py-2 rounded-lg transition">
          Download Backup CSV
        </button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // NO-CODE GOOGLE SHEETS CONNECTION (Via SheetDB.io — Free, No Apps Script!)
    // 1. Go to https://sheetdb.io -> Sign in with Google -> "Create New API"
    // 2. Paste the URL of your Google Sheet and copy your SheetDB API URL.
    // 3. Paste that URL below (e.g. "https://sheetdb.io/api/v1/abc123xyz"):
    // =========================================================================
    const SHEET_API_URL = "PASTE_YOUR_SHEETDB_API_URL_HERE";

    const STORAGE_KEY = "tustin_hills_winter_2027_entries";

    const form = document.getElementById("registrationForm");
    const confirmationCard = document.getElementById("confirmationCard");
    const summaryDetails = document.getElementById("summaryDetails");
    const submitBtn = document.getElementById("submitBtn");

    // Membership toggle
    document.querySelectorAll('input[name="membership"]').forEach(radio => {
      radio.addEventListener("change", () => {
        const notice = document.getElementById("nonMemberNotice");
        if (radio.value.includes("Non-Member") && radio.checked) {
          notice.classList.remove("hidden");
        } else {
          notice.classList.add("hidden");
        }
      });
    });

    // Doubles division toggle
    document.querySelectorAll(".doubles-trigger").forEach(cb => {
      cb.addEventListener("change", () => {
        const anyDoubles = Array.from(document.querySelectorAll(".doubles-trigger")).some(el => el.checked);
        const box = document.getElementById("doublesPartnerBox");
        box.classList.toggle("hidden", !anyDoubles);
      });
    });

    // Partner option toggle
    document.querySelectorAll('input[name="partnerOption"]').forEach(radio => {
      radio.addEventListener("change", () => {
        const nameField = document.getElementById("partnerNameField");
        nameField.classList.toggle("hidden", radio.value !== "Have a partner");
      });
    });

    function getEntries() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
      } catch {
        return [];
      }
    }

    function saveEntryLocally(entry) {
      const entries = getEntries();
      entries.unshift(entry);
      localStorage.setItem(STORAGE_KEY, JSON.stringify(entries));
      updateBadge();
    }

    function updateBadge() {
      document.getElementById("rosterCountBadge").textContent = getEntries().length;
    }
    updateBadge();

    form.addEventListener("submit", async (e) => {
      e.preventDefault();
      let valid = true;

      // Reset errors
      document.querySelectorAll(".error-msg").forEach(el => el.classList.add("hidden"));
      ["contactError", "membershipError", "nonMemberAckError", "divisionError", "partnerOptionError", "partnerNameError", "skillError"]
        .forEach(id => document.getElementById(id).classList.add("hidden"));

      const fullName = document.getElementById("fullName").value.trim();
      const email = document.getElementById("email").value.trim();
      const phone = document.getElementById("phone").value.trim();
      const contactMethod = document.querySelector('input[name="contactMethod"]:checked')?.value || "";
      const membership = document.querySelector('input[name="membership"]:checked')?.value || "";
      const divisions = Array.from(document.querySelectorAll('input[name="divisions"]:checked')).map(el => el.value);
      const anyDoubles = divisions.some(d => d.includes("Doubles"));
      const partnerOption = document.querySelector('input[name="partnerOption"]:checked')?.value || "";
      const partnerName = document.getElementById("partnerName").value.trim();
      const skillTier = document.querySelector('input[name="skillTier"]:checked')?.value || "";
      const notes = document.getElementById("notes").value.trim();

      if (!fullName) {
        document.getElementById("fullName").nextElementSibling.classList.remove("hidden");
        valid = false;
      }
      if (!email || !email.includes("@")) {
        document.getElementById("email").nextElementSibling.classList.remove("hidden");
        valid = false;
      }
      if (!phone) {
        document.getElementById("phone").nextElementSibling.classList.remove("hidden");
        valid = false;
      }
      if (!contactMethod) {
        document.getElementById("contactError").classList.remove("hidden");
        valid = false;
      }
      if (!membership) {
        document.getElementById("membershipError").classList.remove("hidden");
        valid = false;
      } else if (membership.includes("Non-Member") && !document.getElementById("nonMemberAck").checked) {
        document.getElementById("nonMemberAckError").classList.remove("hidden");
        valid = false;
      }
      if (divisions.length === 0) {
        document.getElementById("divisionError").classList.remove("hidden");
        valid = false;
      }
      if (anyDoubles) {
        if (!partnerOption) {
          document.getElementById("partnerOptionError").classList.remove("hidden");
          valid = false;
        } else if (partnerOption === "Have a partner" && !partnerName) {
          document.getElementById("partnerNameError").classList.remove("hidden");
          valid = false;
        }
      }
      if (!skillTier) {
        document.getElementById("skillError").classList.remove("hidden");
        valid = false;
      }

      if (!valid) return;

      const regId = "TH27-" + Math.floor(1000 + Math.random() * 9000);
      const submittedAt = new Date().toLocaleString();
      const doublesPartnerSummary = !anyDoubles
        ? "N/A (Singles Only)"
        : partnerOption === "Have a partner"
          ? `Partner Listed: ${partnerName}`
          : "Needs a Partner";

      const entry = {
        registrationId: regId,
        submittedAt,
        fullName,
        email,
        phone,
        contactMethod,
        membership,
        divisions: divisions.join(", "),
        doublesPartner: doublesPartnerSummary,
        skillTier,
        notes: notes || "None"
      };

      // Disable button while sending
      const originalBtnHtml = submitBtn.innerHTML;
      submitBtn.disabled = true;
      submitBtn.innerHTML = `<span>Submitting to Tustin Hills Ladder...</span>`;

      let sheetSynced = false;
      if (SHEET_API_URL && !SHEET_API_URL.includes("PASTE_YOUR_SHEETDB")) {
        try {
          const response = await fetch(SHEET_API_URL, {
            method: "POST",
            headers: {
              "Accept": "application/json",
              "Content-Type": "application/json"
            },
            body: JSON.stringify({ data: [entry] })
          });
          if (response.ok) {
            sheetSynced = true;
          }
        } catch (err) {
          console.error("Google Sheets sync error:", err);
        }
      }

      saveEntryLocally(entry);
      submitBtn.disabled = false;
      submitBtn.innerHTML = originalBtnHtml;

      // Render Confirmation
      document.getElementById("confirmBadge").textContent = sheetSynced
        ? `ID: ${regId} • Saved to League Sheet`
        : `ID: ${regId} • Registration Confirmed`;

      summaryDetails.innerHTML = `
        <div class="flex justify-between"><span class="text-gray-500">Player:</span><span class="font-bold text-gray-900">${entry.fullName}</span></div>
        <div class="flex justify-between"><span class="text-gray-500">Contact:</span><span class="font-medium text-gray-900">${entry.phone} (${entry.contactMethod})</span></div>
        <div class="flex justify-between"><span class="text-gray-500">Email:</span><span class="font-medium text-gray-900">${entry.email}</span></div>
        <div class="flex justify-between"><span class="text-gray-500">Membership:</span><span class="font-semibold text-gray-900">${entry.membership}</span></div>
        <div class="flex justify-between"><span class="text-gray-500">Division(s):</span><span class="font-bold text-emerald-800">${entry.divisions}</span></div>
        ${anyDoubles ? `<div class="flex justify-between"><span class="text-gray-500">Doubles Partner:</span><span class="font-medium text-gray-900">${entry.doublesPartner}</span></div>` : ""}
        <div class="flex justify-between"><span class="text-gray-500">Skill Tier:</span><span class="font-semibold text-gray-900">${entry.skillTier}</span></div>
        ${notes ? `<div class="pt-2 border-t border-gray-200"><span class="text-gray-500 block text-xs">Notes:</span><span class="text-gray-800">${entry.notes}</span></div>` : ""}
      `;

      form.classList.add("hidden");
      confirmationCard.classList.remove("hidden");
      window.scrollTo({ top: 0, behavior: "smooth" });
    });

    document.getElementById("copySummaryBtn").addEventListener("click", () => {
      const text = summaryDetails.innerText;
      navigator.clipboard.writeText(`Tustin Hills Tennis Ladders 2027 — Registration Summary\n${text}`);
      const btn = document.getElementById("copySummaryBtn");
      btn.textContent = "Copied!";
      setTimeout(() => btn.textContent = "Copy Confirmation Summary", 2000);
    });

    document.getElementById("registerAnotherBtn").addEventListener("click", () => {
      form.reset();
      document.getElementById("nonMemberNotice").classList.add("hidden");
      document.getElementById("doublesPartnerBox").classList.add("hidden");
      document.getElementById("partnerNameField").classList.add("hidden");
      confirmationCard.classList.add("hidden");
      form.classList.remove("hidden");
      window.scrollTo({ top: 0, behavior: "smooth" });
    });

    // Local Preview Modal Logic
    const rosterModal = document.getElementById("rosterModal");
    document.getElementById("openRosterBtn").addEventListener("click", () => {
      const entries = getEntries();
      const list = document.getElementById("rosterList");
      if (entries.length === 0) {
        list.innerHTML = `<p class="text-center text-gray-500 py-8">No local test submissions yet.</p>`;
      } else {
        list.innerHTML = entries.map(item => `
          <div class="border border-gray-200 rounded-xl p-4 bg-gray-50/70 space-y-1">
            <div class="flex items-center justify-between">
              <span class="font-bold text-gray-900">${item.fullName}</span>
              <span class="text-xs font-mono bg-white border border-gray-200 px-2 py-0.5 rounded-sm">${item.registrationId}</span>
            </div>
            <p class="text-xs text-emerald-800 font-semibold">${item.divisions} • ${item.skillTier}</p>
            <p class="text-xs text-gray-600">${item.membership} | ${item.contactMethod}: ${item.phone} | ${item.email}</p>
            ${item.doublesPartner !== "N/A (Singles Only)" ? `<p class="text-xs text-gray-600">Doubles: ${item.doublesPartner}</p>` : ""}
          </div>
        `).join("");
      }
      rosterModal.classList.remove("hidden");
    });

    document.getElementById("closeRosterBtn").addEventListener("click", () => rosterModal.classList.add("hidden"));
    document.getElementById("clearRosterBtn").addEventListener("click", () => {
      localStorage.removeItem(STORAGE_KEY);
      updateBadge();
      rosterModal.classList.add("hidden");
    });

    document.getElementById("exportCsvBtn").addEventListener("click", () => {
      const entries = getEntries();
      if (!entries.length) return;
      const headers = ["Registration ID", "Submitted At", "Full Name", "Email", "Phone", "Preferred Contact", "Membership", "Divisions", "Doubles Partner", "Skill Tier", "Notes"];
      const rows = entries.map(e => [
        e.registrationId, e.submittedAt, e.fullName, e.email, e.phone,
        e.contactMethod, e.membership, e.divisions, e.doublesPartner, e.skillTier, e.notes
      ].map(v => `"${String(v).replace(/"/g, '""')}"`).join(","));
      const csv = [headers.join(","), ...rows].join("\n");
      const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
      const link = document.createElement("a");
      link.href = URL.createObjectURL(blob);
      link.download = "tustin-hills-winter-2027-signups.csv";
      link.click();
    });
  </script>
</body>
</html>
