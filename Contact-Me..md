```html
<section class="contact-section" aria-labelledby="contact-heading">
  <h1 id="contact-heading">Contact Us</h1>
  <p>Send us a message and we’ll get back to you soon.</p>

  <form
    action="/contact"
    method="post"
    class="contact-form"
  >
    <label for="name">Name</label>
    <input
      id="name"
      name="name"
      type="text"
      autocomplete="name"
      required
    >

    <label for="email">Email</label>
    <input
      id="email"
      name="email"
      type="email"
      autocomplete="email"
      required
    >

    <label for="subject">Subject</label>
    <input
      id="subject"
      name="subject"
      type="text"
      required
    >

    <label for="message">Message</label>
    <textarea
      id="message"
      name="message"
      rows="6"
      required
    ></textarea>

    <button type="submit">Send Message</button>
  </form>
</section>

<style>
  .contact-section {
    max-width: 680px;
    margin: 0 auto;
    padding: 3rem 1.25rem;
  }

  .contact-form {
    display: grid;
    gap: 0.75rem;
  }

  .contact-form label {
    font-weight: 600;
  }

  .contact-form input,
  .contact-form textarea {
    width: 100%;
    box-sizing: border-box;
    margin-bottom: 0.5rem;
    padding: 0.75rem;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    font: inherit;
  }

  .contact-form input:focus,
  .contact-form textarea:focus {
    outline: 2px solid #2563eb;
    outline-offset: 1px;
  }

  .contact-form button {
    justify-self: start;
    padding: 0.75rem 1.25rem;
    border: 0;
    border-radius: 6px;
    background: #2563eb;
    color: white;
    font-weight: 600;
    cursor: pointer;
  }
</style>
```