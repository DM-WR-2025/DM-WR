<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Dragon Mart | Customer Care</title>

<style>

/* =====================================================
   RESET
===================================================== */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: #f5f3ef;
    color: #151515;
    overflow-x: hidden;
}

:root {
    --red: #d90012;
    --red-dark: #a9000e;
    --black: #151515;
    --cream: #f5f3ef;
    --white: #ffffff;
    --grey: #707070;
    --border: #dedbd5;
}


/* =====================================================
   HEADER
===================================================== */

.header {
    height: 82px;
    padding: 0 5vw;

    display: flex;
    align-items: center;
    justify-content: space-between;

    background: rgba(245,243,239,0.97);

    border-bottom: 1px solid var(--border);

    position: relative;
    z-index: 10;
}

.logo {
    display: flex;
    align-items: center;
    gap: 18px;
}

.dragon-logo {
    width: 145px;
    max-height: 52px;
    height: auto;
    object-fit: contain;
    display: block;
}

.logo-text {
    padding-left: 18px;
    border-left: 1px solid #d5d1ca;

    font-size: 15px;
    font-weight: 700;
    letter-spacing: 1px;
}

.logo-text span {
    display: block;

    margin-top: 5px;

    font-size: 8px;
    font-weight: 500;

    letter-spacing: 1.7px;

    color: #777;
}

.dubai-holding {
    display: flex;
    align-items: center;
}

.dubai-logo {
    width: 145px;
    max-height: 48px;
    height: auto;
    object-fit: contain;
}


/* =====================================================
   HERO
===================================================== */

.hero {
    min-height: 650px;

    position: relative;

    display: flex;
    align-items: center;

    padding: 80px 5vw;

    overflow: hidden;

    background: #e9e6df;
}

.hero-background {
    position: absolute;
    inset: 0;

    background-image: url("https://cdn.prod.website-files.com/696094c1bcca97b3c9b04694/69f86b3553d2f368980a1b23_about%20us.avif");

    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;

    z-index: 0;

    transform: scale(1.02);
}
.hero-overlay {
    position: absolute;
    inset: 0;

    z-index: 1;

    background:
        linear-gradient(
            90deg,
            rgba(245,243,239,.96) 0%,
            rgba(245,243,239,.82) 35%,
            rgba(245,243,239,.42) 65%,
            rgba(245,243,239,.18) 100%
        );
}

.hero-content {
    width: 58%;

    position: relative;

    z-index: 3;
}

.eyebrow {
    color: var(--red);

    font-size: 10px;
    font-weight: 700;

    letter-spacing: 2.5px;

    text-transform: uppercase;

    margin-bottom: 22px;
}

.hero h1 {
    font-size: clamp(55px, 6vw, 72px);

    line-height: .94;

    letter-spacing: -3.5px;

    font-weight: 800;
}

.hero h1 span {
    color: var(--red);
}

.hero-description {
    max-width: 480px;

    margin-top: 28px;

    color: #555;

    font-size: 15px;

    line-height: 1.7;
}

.scroll {
    position: absolute;

    bottom: 28px;
    left: 5vw;

    display: flex;
    align-items: center;

    gap: 10px;

    color: #555;

    font-size: 9px;

    letter-spacing: 1.8px;

    text-transform: uppercase;

    z-index: 3;
}

.scroll-line {
    width: 45px;
    height: 1px;
    background: #777;
}


/* =====================================================
   HELP SECTION
===================================================== */

.help {
    padding: 100px 5vw;

    background: #fff;
}

.section-label {
    color: var(--red);

    font-size: 9px;

    letter-spacing: 2.5px;

    font-weight: 700;

    text-transform: uppercase;

    margin-bottom: 18px;
}

.help h2 {
    font-size: clamp(42px, 5vw, 58px);

    letter-spacing: -2.5px;

    line-height: .95;

    max-width: 650px;

    margin-bottom: 50px;
}

.help-grid {
    display: grid;

    grid-template-columns: repeat(2, 1fr);

    gap: 2px;

    background: #dedbd5;

    max-width: 1050px;
}

.help-card {
    background: #fff;

    min-height: 300px;

    padding: 35px;

    display: flex;

    flex-direction: column;

    justify-content: space-between;

    transition: .3s ease;

    cursor: pointer;
}

.help-card:hover {
    background: #f7f5f1;

    transform: translateY(-3px);
}

.card-number {
    color: #aaa;

    font-size: 10px;

    letter-spacing: 2px;
}

.help-card h3 {
    font-size: 30px;

    letter-spacing: -1px;

    margin-bottom: 12px;
}

.help-card p {
    color: #777;

    max-width: 350px;

    line-height: 1.6;

    font-size: 14px;
}

.card-arrow {
    align-self: flex-end;

    width: 44px;
    height: 44px;

    border: 1px solid #ccc;

    display: flex;

    align-items: center;
    justify-content: center;

    font-size: 18px;

    transition: .2s;
}

.help-card:hover .card-arrow {
    background: var(--red);

    color: white;

    border-color: var(--red);
}


/* =====================================================
   FORM SECTION
===================================================== */

.form-section {
    display: none;

    padding: 100px 5vw;

    background: #f5f3ef;

    position: relative;

    overflow: hidden;
}

.form-section.active {
    display: block;

    animation: fadeIn .45s ease;
}

@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.form-title {
    max-width: 900px;

    margin-bottom: 50px;

    position: relative;

    z-index: 2;
}

.back {
    color: var(--red);

    font-size: 10px;

    letter-spacing: 1.8px;

    text-transform: uppercase;

    cursor: pointer;

    margin-bottom: 22px;

    display: inline-block;
}

.form-title h2 {
    font-size: clamp(42px, 5vw, 58px);

    letter-spacing: -3px;

    line-height: .95;
}

.form-title p {
    color: #777;

    margin-top: 20px;

    max-width: 550px;

    line-height: 1.7;

    font-size: 14px;
}


/* =====================================================
   FORM BOX
===================================================== */

.form-box {
    max-width: 950px;

    background: #fff;

    padding: 45px;

    border: 1px solid #ddd9d2;

    position: relative;

    z-index: 2;
}

.form-type {
    margin-bottom: 35px;

    padding-bottom: 20px;

    border-bottom: 1px solid #e5e2dc;

    color: var(--red);

    font-size: 10px;

    letter-spacing: 2px;

    font-weight: 700;

    text-transform: uppercase;
}

.form-grid {
    display: grid;

    grid-template-columns: repeat(2, 1fr);

    gap: 24px 20px;
}

.form-group {
    display: flex;

    flex-direction: column;
}

.form-group.full {
    grid-column: 1 / -1;
}

.form-group label {
    font-size: 10px;

    font-weight: 700;

    letter-spacing: 1px;

    text-transform: uppercase;

    margin-bottom: 9px;
}

.form-group label span {
    color: var(--red);
}

input,
select,
textarea {
    width: 100%;

    padding: 15px 14px;

    border: 1px solid #d8d5cf;

    background: #faf9f7;

    color: #151515;

    outline: none;

    font-size: 14px;

    font-family: inherit;

    transition: .2s;
}

input:focus,
select:focus,
textarea:focus {
    border-color: var(--red);

    background: white;

    box-shadow:
        0 0 0 3px rgba(217,0,18,.06);
}

textarea {
    min-height: 150px;

    resize: vertical;

    line-height: 1.6;
}


/* =====================================================
   CONDITIONAL FIELDS
===================================================== */

.conditional-field {
    display: none;
}

.conditional-field.show {
    display: flex;

    animation: fadeIn .25s ease;
}


/* =====================================================
   SUBMIT
===================================================== */

.form-submit {
    margin-top: 35px;

    display: flex;

    justify-content: flex-end;
}

.submit {
    padding: 15px 32px;

    background: var(--red);

    color: white;

    border: none;

    font-weight: 700;

    font-size: 11px;

    letter-spacing: 1px;

    cursor: pointer;

    transition: .2s;
}

.submit:hover {
    background: var(--red-dark);

    transform: translateY(-2px);
}


/* =====================================================
   FOOTER
===================================================== */

.footer {
    padding: 38px 5vw;

    background: #171717;

    color: #999;

    display: flex;

    justify-content: space-between;

    font-size: 10px;

    letter-spacing: .5px;
}


/* =====================================================
   SUCCESS POPUP
===================================================== */

.success {
    position: fixed;

    inset: 0;

    background: rgba(0,0,0,.65);

    display: none;

    align-items: center;
    justify-content: center;

    z-index: 999;

    padding: 20px;
}

.success-box {
    width: min(480px, 100%);

    background: white;

    padding: 45px;

    text-align: center;

    box-shadow:
        0 30px 80px rgba(0,0,0,.25);

    animation: popupIn .3s ease;
}

@keyframes popupIn {
    from {
        opacity: 0;
        transform: scale(.96);
    }

    to {
        opacity: 1;
        transform: scale(1);
    }
}

.success-check {
    width: 58px;
    height: 58px;

    background: var(--red);

    color: white;

    border-radius: 50%;

    display: flex;

    align-items: center;
    justify-content: center;

    margin: 0 auto 22px;

    font-size: 25px;
}

.success-box h2 {
    font-size: 28px;

    margin-bottom: 10px;
}

.success-box p {
    color: #777;

    line-height: 1.6;

    font-size: 14px;
}

.ticket {
    margin: 22px 0;

    padding: 17px;

    background: #f5f3ef;

    color: var(--red);

    font-weight: 800;

    letter-spacing: 1.8px;

    font-size: 16px;
}

.close {
    background: #151515;

    color: white;

    border: none;

    padding: 12px 28px;

    cursor: pointer;

    font-size: 10px;

    font-weight: 700;

    letter-spacing: 1px;
}


/* =====================================================
   MOBILE
===================================================== */

@media(max-width: 800px) {

    .header {
        padding: 0 18px;
        height: 72px;
    }

    .dragon-logo {
        width: 110px;
        max-height: 42px;
    }

    .logo-text {
        display: none;
    }

    .dubai-logo {
        width: 105px;
        max-height: 38px;
    }

    .hero {
        min-height: 650px;

        padding:
            65px 20px 50px;

        align-items: center;
    }

    .hero-background {
        background-position: 60% center;
    }

    .hero-overlay {
        background:
            linear-gradient(
                180deg,
                rgba(245,243,239,.96) 0%,
                rgba(245,243,239,.78) 45%,
                rgba(245,243,239,.35) 100%
            );
    }

    .hero-content {
        width: 100%;
    }

    .hero h1 {
        font-size: 48px;
        letter-spacing: -2.5px;
    }

    .hero-description {
        font-size: 14px;
        max-width: 400px;
    }

    .help {
        padding: 75px 20px;
    }

    .help h2 {
        font-size: 45px;
    }

    .help-grid {
        grid-template-columns: 1fr;
    }

    .help-card {
        min-height: 270px;
        padding: 30px;
    }

    .form-section {
        padding: 75px 20px;
    }

    .form-box {
        padding: 28px 20px;
    }

    .form-grid {
        grid-template-columns: 1fr;
    }

    .form-group.full {
        grid-column: auto;
    }

    .form-title h2 {
        font-size: 45px;
        letter-spacing: -2.5px;
    }

    .form-submit {
        justify-content: stretch;
    }

    .submit {
        width: 100%;
    }

    .footer {
        flex-direction: column;
        gap: 10px;
    }

}

</style>

</head>


<body>


<!-- =====================================================
     HEADER
===================================================== -->

<header class="header">

    <div class="logo">

        <img
    src="https://cdn.prod.website-files.com/696094c1bcca97b3c9b04694/6960d1734b311125c16df422_dragon-mart-logo.svg"
    alt="Dragon Mart Logo"
    class="dragon-logo"
>

        <div class="logo-text">

            CUSTOMER CARE

            <span>
                CUSTOMER EXPERIENCE
            </span>

        </div>

    </div>


    <div class="dubai-holding">

        <img
            src="https://raw.githubusercontent.com/DM-WR-2025/Forms/e920ce0e35791729e6d1436d01a49c8a8872395d/DUBAI%20HOLDING%20LOGO.png"
            alt="Dubai Holding Logo"
            class="dubai-logo"
        >

    </div>

</header>


<!-- =====================================================
     HERO
===================================================== -->

<section class="hero">

    <div class="hero-background"></div>

    <div class="hero-overlay"></div>

    <div class="hero-content">

        <div class="eyebrow">
            DRAGON MART · CUSTOMER CARE
        </div>

        <h1>
            We're
            <br>
            <span>listening.</span>
        </h1>

        <p class="hero-description">

            Your experience at Dragon Mart matters.
            Tell us what happened, share your feedback,
            or let us know how we can serve you better.

        </p>

    </div>

    <div class="scroll">

        <span class="scroll-line"></span>

        SCROLL TO EXPLORE

    </div>

</section>


<!-- =====================================================
     HELP
===================================================== -->

<section
    class="help"
    id="help"
>

    <div class="section-label">
        CUSTOMER SUPPORT
    </div>

    <h2>
        How can<br>
        we help?
    </h2>


    <div class="help-grid">


        <!-- COMPLAINT -->

        <div
            class="help-card"
            onclick="openForm('Complaint')"
        >

            <div class="card-number">
                01
            </div>

            <div>

                <h3>
                    Complaint
                </h3>

                <p>
                    Report an issue or problem
                    you experienced at Dragon Mart.
                    Our team will investigate and assist.
                </p>

            </div>

            <div class="card-arrow">
                →
            </div>

        </div>


        <!-- FEEDBACK -->

        <div
            class="help-card"
            onclick="openForm('Feedback')"
        >

            <div class="card-number">
                02
            </div>

            <div>

                <h3>
                    Feedback
                </h3>

                <p>
                    Share your experience,
                    suggestion or feedback
                    with our team.
                </p>

            </div>

            <div class="card-arrow">
                →
            </div>

        </div>

    </div>

</section>


<!-- =====================================================
     FORM
===================================================== -->

<section
    class="form-section"
    id="formSection"
>


    <div class="form-title">

        <div
            class="back"
            onclick="backToHelp()"
        >
            ← Back
        </div>

        <h2 id="formHeading">
            Tell us what happened.
        </h2>

        <p id="formDescription">

            Please provide the details below.
            Your request will be sent to the
            relevant Dragon Mart team.

        </p>

    </div>


    <div class="form-box">


        <div
            class="form-type"
            id="formType"
        >
            COMPLAINT
        </div>


        <form id="customerForm">


            <div class="form-grid">


                <!-- FULL NAME -->

                <div class="form-group">

                    <label>
                        Full Name <span>*</span>
                    </label>

                    <input
                        type="text"
                        name="name"
                        placeholder="Your name"
                        required
                    >

                </div>


                <!-- MOBILE -->

                <div class="form-group">

                    <label>
                        Mobile Number <span>*</span>
                    </label>

                    <input
                        type="tel"
                        name="mobile"
                        placeholder="+971 XX XXX XXXX"
                        required
                    >

                </div>


                <!-- EMAIL -->

                <div class="form-group full">

                    <label>
                        Email Address <span>*</span>
                    </label>

                    <input
                        type="email"
                        name="email"
                        placeholder="your@email.com"
                        required
                    >

                </div>


                <!-- COMPLAINT CATEGORY -->

                <div
                    class="form-group"
                    id="complaintCategoryGroup"
                >

                    <label>
                        Complaint Category <span>*</span>
                    </label>

                    <select
                        name="complaintCategory"
                        id="complaintCategory"
                    >

                        <option value="">
                            Select category
                        </option>

                        <option value="Maintenance">
                            Maintenance
                        </option>

                        <option value="Cleaning">
                            Cleaning
                        </option>

                        <option value="Security">
                            Security
                        </option>

                        <option value="Parking">
                            Parking
                        </option>

                        <option value="Mall Service">
                            Mall Service
                        </option>

                        <option value="Tenant / Shop">
                            Tenant / Shop
                        </option>

                        <option value="Customer Service">
                            Customer Service
                        </option>

                        <option value="Facilities">
                            Facilities
                        </option>

                        <option value="Other">
                            Other
                        </option>

                    </select>

                </div>


                <!-- FEEDBACK SERVICE -->

                <div
                    class="form-group"
                    id="feedbackServiceGroup"
                    style="display:none;"
                >

                    <label>
                        Mall Service <span>*</span>
                    </label>

                    <select
                        name="feedbackService"
                        id="feedbackService"
                    >

                        <option value="">
                            Select service
                        </option>

                        <option value="Porter">
                            Porter
                        </option>

                        <option value="Easy Taxi">
                            Easy Taxi
                        </option>

                        <option value="Customer Service">
                            Customer Service
                        </option>

                        <option value="Mall Experience">
                            Mall Experience
                        </option>

                        <option value="Facilities">
                            Facilities
                        </option>

                        <option value="Other">
                            Other
                        </option>

                    </select>

                </div>


                <!-- CUSTOMER SERVICE STAFF -->

                <div
                    class="form-group conditional-field"
                    id="staffGroup"
                >

                    <label>
                        Customer Service Team Member
                        <span>*</span>
                    </label>

                    <select
                        name="staff"
                        id="staff"
                    >

                        <option value="">
                            Select team member
                        </option>

                        <option value="Marie">
                            Marie
                        </option>

                        <option value="Varun">
                            Varun
                        </option>

                        <option value="Anjum">
                            Anjum
                        </option>

                        <option value="Afrith">
                            Afrith
                        </option>

                    </select>

                </div>


                <!-- CUSTOMER SERVICE LOCATION -->

                <div
                    class="form-group conditional-field"
                    id="staffLocationGroup"
                >

                    <label>
                        Customer Service Location
                        <span>*</span>
                    </label>

                    <select
                        name="staffLocation"
                        id="staffLocation"
                    >

                        <option value="">
                            Select location
                        </option>

                        <option value="BA">
                            BA
                        </option>

                        <option value="F">
                            F
                        </option>

                        <option value="H">
                            H
                        </option>

                        <option value="GA">
                            GA
                        </option>

                        <option value="GD">
                            GD
                        </option>

                    </select>

                </div>


                <!-- GENERAL LOCATION -->

                <div
                    class="form-group full"
                    id="generalLocationGroup"
                >

                    <label>
                        Location <span>*</span>
                    </label>

                    <input
                        type="text"
                        name="location"
                        id="generalLocation"
                        placeholder="Example: Dragon Mart 1 · Ground Floor · Shop 123"
                        required
                    >

                </div>


                <!-- MESSAGE -->

                <div class="form-group full">

                    <label>
                        Complaint / Feedback <span>*</span>
                    </label>

                    <textarea
                        name="message"
                        placeholder="Please tell us what happened or share your feedback..."
                        required
                    ></textarea>

                </div>


                <!-- ATTACHMENT -->

                <div class="form-group full">

                    <label>
                        Attachment
                    </label>

                    <input
                        type="file"
                        name="attachment"
                        accept="image/*,.pdf"
                    >

                </div>


            </div>


            <div class="form-submit">

                <button
                    type="submit"
                    class="submit"
                >
                    SUBMIT REQUEST →
                </button>

            </div>


        </form>

    </div>

</section>


<!-- =====================================================
     FOOTER
===================================================== -->

<footer class="footer">

    <div>
        © Dragon Mart · Customer Care
    </div>

    <div>
        A Dubai Holding Company
    </div>

</footer>


<!-- =====================================================
     SUCCESS POPUP
===================================================== -->

<div
    class="success"
    id="success"
>

    <div class="success-box">

        <div class="success-check">
            ✓
        </div>

        <h2>
            Thank you.
        </h2>

        <p>

            Your request has been received.
            Our team will review it and keep you
            updated by email.

        </p>

        <div
            class="ticket"
            id="ticket"
        >
            DM-2026-00001
        </div>

        <p>

            Please keep your ticket number
            for future reference.

        </p>

        <br>

        <button
            class="close"
            onclick="closeSuccess()"
        >
            DONE
        </button>

    </div>

</div>


<script>

/* =====================================================
   ELEMENTS
===================================================== */

const formSection =
    document.getElementById("formSection");

const formHeading =
    document.getElementById("formHeading");

const formDescription =
    document.getElementById("formDescription");

const formType =
    document.getElementById("formType");

const complaintCategoryGroup =
    document.getElementById(
        "complaintCategoryGroup"
    );

const feedbackServiceGroup =
    document.getElementById(
        "feedbackServiceGroup"
    );

const complaintCategory =
    document.getElementById(
        "complaintCategory"
    );

const feedbackService =
    document.getElementById(
        "feedbackService"
    );

const staffGroup =
    document.getElementById(
        "staffGroup"
    );

const staff =
    document.getElementById(
        "staff"
    );

const staffLocationGroup =
    document.getElementById(
        "staffLocationGroup"
    );

const staffLocation =
    document.getElementById(
        "staffLocation"
    );

const generalLocationGroup =
    document.getElementById(
        "generalLocationGroup"
    );

const generalLocation =
    document.getElementById(
        "generalLocation"
    );

const success =
    document.getElementById(
        "success"
    );

const customerForm =
    document.getElementById(
        "customerForm"
    );


/* =====================================================
   OPEN FORM
===================================================== */

function openForm(type) {

    formSection.classList.add("active");

    if (type === "Complaint") {

        formType.textContent =
            "COMPLAINT";

        formHeading.textContent =
            "Tell us what happened.";

        formDescription.textContent =
            "Please provide the details below. " +
            "Your complaint will be sent to the " +
            "relevant Dragon Mart team.";

        complaintCategoryGroup.style.display =
            "flex";

        feedbackServiceGroup.style.display =
            "none";

        staffGroup.classList.remove("show");

        staffLocationGroup.classList.remove("show");

        complaintCategory.required = true;

        feedbackService.required = false;

        staff.required = false;

        staffLocation.required = false;

    }


    if (type === "Feedback") {

        formType.textContent =
            "FEEDBACK";

        formHeading.textContent =
            "Tell us what you think.";

        formDescription.textContent =
            "Share your experience, suggestion " +
            "or feedback with the Dragon Mart team.";

        complaintCategoryGroup.style.display =
            "none";

        feedbackServiceGroup.style.display =
            "flex";

        complaintCategory.required = false;

        feedbackService.required = true;

        staff.required = false;

        staffLocation.required = false;

        staffGroup.classList.remove("show");

        staffLocationGroup.classList.remove("show");

    }


    formSection.scrollIntoView({
        behavior: "smooth"
    });

}


/* =====================================================
   FEEDBACK SERVICE
===================================================== */

feedbackService.addEventListener(
    "change",
    function() {

        if (
            this.value === "Customer Service"
        ) {

            staffGroup.classList.add(
                "show"
            );

            staff.required = true;

        }

        else {

            staffGroup.classList.remove(
                "show"
            );

            staff.required = false;

            staff.value = "";


            staffLocationGroup.classList.remove(
                "show"
            );

            staffLocation.required = false;

            staffLocation.value = "";

        }

    }
);


/* =====================================================
   STAFF → LOCATION
===================================================== */

staff.addEventListener(
    "change",
    function() {

        if (this.value !== "") {

            staffLocationGroup.classList.add(
                "show"
            );

            staffLocation.required = true;

        }

        else {

            staffLocationGroup.classList.remove(
                "show"
            );

            staffLocation.required = false;

            staffLocation.value = "";

        }

    }
);


/* =====================================================
   BACK TO HELP
===================================================== */

function backToHelp() {

    formSection.classList.remove(
        "active"
    );

    customerForm.reset();

    staffGroup.classList.remove(
        "show"
    );

    staffLocationGroup.classList.remove(
        "show"
    );

    feedbackServiceGroup.style.display =
        "none";

    complaintCategoryGroup.style.display =
        "flex";

    document
        .getElementById("help")
        .scrollIntoView({
            behavior: "smooth"
        });

}


/* =====================================================
   SUBMIT
===================================================== */

customerForm.addEventListener(
    "submit",
    async function(event) {

        event.preventDefault();


        /* ==========================================
           GOOGLE APPS SCRIPT URL
        ========================================== */

        const SCRIPT_URL =
            "https://script.google.com/macros/s/AKfycbwhVdgIhKuHGHEvMJMIoxuUfrqz33MAj6gEnptTjrVP6ed3OoFVqBkLFyxULfk37FoaRQ/exec";


        /* ==========================================
           BUTTON
        ========================================== */

        const submitButton =
            customerForm.querySelector(
                ".submit"
            );

        submitButton.disabled = true;

        submitButton.textContent =
            "SUBMITTING...";


        /* ==========================================
           FORM DATA
        ========================================== */

        const formData =
            new FormData(customerForm);


        /* ==========================================
           CREATE DATA OBJECT
        ========================================== */

        const data = {

            name:
                formData.get("name") || "",

            mobile:
                formData.get("mobile") || "",

            email:
                formData.get("email") || "",

            requestType:
                formType.textContent.trim(),

            complaintCategory:
                formData.get(
                    "complaintCategory"
                ) || "",

            feedbackService:
                formData.get(
                    "feedbackService"
                ) || "",

            staff:
                formData.get("staff") || "",

            staffLocation:
                formData.get(
                    "staffLocation"
                ) || "",

            location:
                formData.get("location") || "",

            message:
                formData.get("message") || "",

            attachment:
                formData.get("attachment")?.name || ""

        };


        /* ==========================================
           SEND TO GOOGLE SHEETS
        ========================================== */

        try {

            const response =
                await fetch(
                    SCRIPT_URL,
                    {

                        method: "POST",

                        body:
                            JSON.stringify(data)

                    }
                );


            const result =
                await response.json();


            /* ======================================
               SUCCESS
            ====================================== */

            if (
                result.success
            ) {

                document.getElementById(
                    "ticket"
                ).textContent =
                    result.ticket;


                success.style.display =
                    "flex";


                customerForm.reset();


                staffGroup.classList.remove(
                    "show"
                );


                staffLocationGroup.classList.remove(
                    "show"
                );


                submitButton.disabled =
                    false;


                submitButton.textContent =
                    "SUBMIT REQUEST →";


            } else {

                throw new Error(
                    result.error ||
                    "Submission failed"
                );

            }


        } catch (error) {

            console.error(error);


            alert(
                "Sorry, we could not submit your request. Please try again."
            );


            submitButton.disabled =
                false;


            submitButton.textContent =
                "SUBMIT REQUEST →";

        }

    }
);

/* =====================================================
   CLOSE SUCCESS
===================================================== */

function closeSuccess() {

    success.style.display =
        "none";

    customerForm.reset();

    staffGroup.classList.remove(
        "show"
    );

    staffLocationGroup.classList.remove(
        "show"
    );

}


/* =====================================================
   CLOSE POPUP OUTSIDE
===================================================== */

success.addEventListener(
    "click",
    function(event) {

        if (
            event.target === success
        ) {

            closeSuccess();

        }

    }
);

</script>

</body>
</html>
