<div style="text-align: center; font-family: sans-serif; padding: 20px;">
  <h1 id="colorHeading" style="color: #ff595e; font-size: 28px; margin-bottom: 20px; transition: color 1s ease;">
    Click the image below to open a page
  </h1>

  <a href="https://nameluqman.github.io/file-converter/" target="_blank">
    <img 
      src="https://github.com/user-attachments/assets/2bbd356b-e8b6-4790-9b99-b983eecabbac" 
      alt="File Converter Screenshot" 
      style="max-width: 100%; height: auto; border: 2px solid #dddddd; border-radius: 8px;"
    />
  </a>
</div>

<script>
  const colors = ['#ff595e', '#ffca3a', '#8ac926', '#1982c4', '#6a4c93'];
  let index = 0;

  setInterval(() => {
    index = (index + 1) % colors.length;
    document.getElementById('colorHeading').style.color = colors[index];
  }, 1000);
</script>
