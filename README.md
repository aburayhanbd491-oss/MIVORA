
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MIVORA - Connect Beyond Borders</title>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
*{box-sizing:border-box}
body{
  margin:0;
  font-family:Arial,sans-serif;
  background:#f1f3f8;
  color:#202638;
}
header{
  background:#202b50;
  color:white;
  padding:18px;
  text-align:center;
}
header h1{margin:0;color:#65e0c0}
header p{margin:6px 0 0}
.container{
  max-width:500px;
  margin:35px auto;
  padding:20px;
}
.card{
  background:white;
  padding:25px;
  border-radius:15px;
  box-shadow:0 4px 18px #0001;
}
h2{text-align:center}
input,button{
  width:100%;
  padding:13px;
  margin:9px 0;
  border-radius:8px;
  font-size:16px;
}
input{border:1px solid #ccd2df}
button{
  border:0;
  background:#263c70;
  color:white;
  font-weight:bold;
  cursor:pointer;
}
button:hover{opacity:.9}
.secondary{
  background:#e8edf7;
  color:#263c70;
}
.message{
  padding:10px;
  margin-top:12px;
  border-radius:8px;
  font-size:14px;
  overflow-wrap:anywhere;
}
#dashboard{display:none}
#status{text-align:center;color:#53617c}
footer{text-align:center;color:#778;margin:25px}
</style>
</head>

<body>

<header>
  <h1>MIVORA</h1>
  <p>Connect Beyond Borders</p>
</header>

<div class="container">

  <div class="card" id="authBox">
    <h2 id="formTitle">Welcome to MIVORA</h2>
    <p id="formSubtitle" style="text-align:center">
      Login to your account
    </p>

    <form id="authForm">
      <input
        type="email"
        id="email"
        placeholder="Your Email Address"
        required
      >

      <input
        type="password"
        id="password"
        placeholder="Password (minimum 8 characters)"
        minlength="8"
        required
      >

      <button type="submit" id="submitBtn">Login</button>
    </form>

    <button class="secondary" id="toggleBtn" type="button">
      Create New Account
    </button>

    <button class="secondary" id="forgotBtn" type="button">
      Forgot Password?
    </button>

    <div id="message" class="message" aria-live="polite"></div>
  </div>

  <div class="card" id="dashboard">
    <h2>Welcome to MIVORA!</h2>
    <p>Your account is successfully connected.</p>
    <p><b>Email:</b> <span id="userEmail"></span></p>

    <button id="logoutBtn">Logout</button>
  </div>

</div>

<footer>
  MIVORA © 2026 | Connect Beyond Borders
</footer>

<script>
// ======================================
// MIVORA SUPABASE CONFIGURATION
// নিজের Project URL ও Publishable Key বসান
// ======================================

const SUPABASE_URL = "YOUR_PROJECT_URL";
const SUPABASE_PUBLISHABLE_KEY = "YOUR_PUBLISHABLE_KEY";

const { createClient } = supabase;

const db = createClient(
  SUPABASE_URL,
  SUPABASE_PUBLISHABLE_KEY
);

// ======================================
// ELEMENTS
// ======================================

const authBox = document.getElementById("authBox");
const dashboard = document.getElementById("dashboard");
const authForm = document.getElementById("authForm");
const emailInput = document.getElementById("email");
const passwordInput = document.getElementById("password");
const message = document.getElementById("message");

let isSignup = false;

function showMessage(text) {
  message.textContent = text;
}

function setLoading(loading) {
  document.getElementById("submitBtn").disabled = loading;
  document.getElementById("submitBtn").textContent =
    loading ? "Please wait..." : (isSignup ? "Create Account" : "Login");
}

function updateForm() {
  document.getElementById("formTitle").textContent =
    isSignup ? "Create Your Account" : "Welcome to MIVORA";

  document.getElementById("formSubtitle").textContent =
    isSignup ? "Join MIVORA today" : "Login to your account";

  document.getElementById("submitBtn").textContent =
    isSignup ? "Create Account" : "Login";

  document.getElementById("toggleBtn").textContent =
    isSignup ? "Already have an account? Login" : "Create New Account";

  document.getElementById("forgotBtn").style.display =
    isSignup ? "none" : "block";

  showMessage("");
}

// ======================================
// SIGN UP / LOGIN
// ======================================

authForm.addEventListener("submit", async function(event) {
  event.preventDefault();

  const email = emailInput.value.trim();
  const password = passwordInput.value;

  setLoading(true);
  showMessage("");

  try {
    let result;

    if (isSignup) {
      result = await db.auth.signUp({
        email: email,
        password: password,
        options: {
          emailRedirectTo: window.location.origin
        }
      });

      if (!result.error) {
        showMessage(
          "Registration submitted! Please check your email and confirm your account."
        );
      }

    } else {
      result = await db.auth.signInWithPassword({
        email: email,
        password: password
      });

      if (!result.error) {
        showMessage("Login successful!");
      }
    }

    if (result.error) {
      showMessage(result.error.message);
    }

  } catch (error) {
    showMessage("Something went wrong. Please try again.");
  }

  setLoading(false);
});

// ======================================
// SWITCH LOGIN / SIGNUP
// ======================================

document.getElementById("toggleBtn").addEventListener("click", function() {
  isSignup = !isSignup;
  updateForm();
});

// ======================================
// FORGOT PASSWORD
// ======================================

document.getElementById("forgotBtn").addEventListener("click", async function() {
  const email = emailInput.value.trim();

  if (!email) {
    showMessage("Please enter your email address first.");
    return;
  }

  const { error } = await db.auth.resetPasswordForEmail(email, {
    redirectTo: window.location.origin
  });

  if (error) {
    showMessage(error.message);
  } else {
    showMessage("Password reset link sent. Please check your email.");
  }
});

// ======================================
// LOGOUT
// ======================================

document.getElementById("logoutBtn").addEventListener("click", async function() {
  const { error } = await db.auth.signOut();

  if (error) {
    showMessage(error.message);
  }
});

// ======================================
// AUTHENTICATION STATE
// ======================================

async function showUser(user) {
  if (user) {
    authBox.style.display = "none";
    dashboard.style.display = "block";
    document.getElementById("userEmail").textContent = user.email;
  } else {
    authBox.style.display = "block";
    dashboard.style.display = "none";
  }
}

db.auth.onAuthStateChange((event, session) => {
  showUser(session?.user || null);
});

db.auth.getSession().then(({ data, error }) => {
  if (error) {
    showMessage(error.message);
    return;
  }
  showUser(data.session?.user || null);
});

updateForm();

</script>
</body>
</html>
const SUPABASE_URL = "(https://ujwvowobpgkfosekmqvz.supabase.co)";
const SUPABASE_PUBLISHABLE_KEY = "sb_publishable_JqayXOvt2IlCrdEezNDirw_lLtT--R3";
