<!DOCTYPE html>
<html lang="gu">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>અમારી પતંગ દુકાનનું મેનૂ</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-image: url('https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQvNVtQo5VslTCtJap9y7GvRe6pzqHm_r4iSQ&s');
			background-size: cover; /* ઇમેજને સ્ક્રીન પર કવર કરવા માટે */
            background-attachment: fixed; /* ઇમેજને ફિક્સ્ડ રાખવા માટે, સ્ક્રોલ ન થાય */
            background-position: center; /* ઇમેજને સેન્ટરમાં રાખવા માટે */
            background-repeat: no-repeat; /* ઇમેજને રિપીટ ન કરવા માટે */
            margin: 0;
            padding: 20px;
        }
		
	  h1 {
            text-align: center;
            color: #333;
            background-color: skyblue;
            padding: 10px;
            border-radius: 8px;
        }
        .menu-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
        }
        .menu-item {
            background-image: url('https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQCxlObxuXf3VEknTQC_WHAiPaFe8hjGIovLw&s');
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            background-color: rgba(255, 255, 255, 0.7);
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            text-align: center; /* બધો ટેક્સ્ટ સેન્ટરમાં એલાઇન */
        }
		.menu-item img {
            width: 100%;
            height: auto;
            object-fit: cover;
            border-radius: 8px;
            margin-bottom: 10px;
        }
        .menu-item h2 {
            margin: 10px 0;
            color: black;
        }
        .menu-item p {
            margin: 5px 0;
            color: black;
        }
        .price {
            font-weight: bold;
            color: black;
        }
        /* મોબાઇલ માટે રેસ્પોન્સિવ */
        @media (max-width: 768px) {
            .menu-container {
                grid-template-columns: repeat(2, 1fr);
            }
        }
		 @media (max-width: 480px) {
            .menu-container {
                grid-template-columns: 1fr;
            }
        }

    </style>
</head>
<body>
    <h1>ખંભાતના સ્પેશ્યલ પતંગ</br></br>ROYAL BROTHE'S</h1>
    
    <div class="menu-container">
        <div class="menu-item">
            <img src="">
			<h2>ફોટો પ્રિન્ટ</h2>
            <p>ફોટો પ્રિન્ટ વાળી રંગીન પતંગ, આકર્ષક ડિઝાઇન।</p>
            <p class="price">₹35</p>
        </div>
        
        <div class="menu-item">
            <img src="">
			<h2>પત્તા ચીલ</h2>
            <p>પત્તા જેવી ચીલ પતંગ, ઉડાવવી સરળ અને મજબૂત।</p>
            <p class="price">₹45</p>
        </div>
        
        <div class="menu-item">
            <img src="">
			<h2>34 મેટલ ચપટ</h2>
            <p>મેટલ ચપટ વાળી 34 ઇંચની પતંગ, યુદ્ધ માટે બેસ્ટ।</p>
            <p class="price">₹250</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="ચંટ પતંગની ઇમેજ">
            <h2>ચંટ</h2>
            <p>ચંટ પતંગ, ટ્રેડિશનલ અને ફ્લેક્સિબલ ડિઝાઇન।</p>
            <p class="price">₹60</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="રંગીલા પતંગની ઇમેજ">
            <h2>રંગીલા</h2>
            <p>રંગીલા પતંગ, બહુ રંગીન અને મજેદાર ઉડાવવા માટે।</p>
            <p class="price">₹35</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="30 પીવીસી પતંગની ઇમેજ">
            <h2>30 પીવીસી</h2>
            <p>પીવીસી મટીરિયલની 30 ઇંચની પતંગ, હલકી અને ટકાઉ।</p>
            <p class="price">₹40</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="34 ફોટો પ્રિન્ટ પતંગની ઇમેજ">
            <h2>34 ફોટો પ્રિન્ટ</h2>
            <p>34 ઇંચની ફોટો પ્રિન્ટ પતંગ, કસ્ટમ ડિઝાઇન સાથે।</p>
            <p class="price">₹80</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="લખનવી પતંગની ઇમેજ">
            <h2>લખનવી</h2>
            <p>લખનૌ સ્ટાઇલની પતંગ, ટ્રેડિશનલ અને શાનદાર।</p>
            <p class="price">₹70</p>
        </div>
        
        <div class="menu-item">
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSWw2fESfpB703tsCPDAy2bd5fWg0hyHkTNTg&s" alt="પ્લેન ચીલ પતંગની ઇમેજ">
            <h2>પ્લેન ચીલ</h2>
            <p>સાદી ચીલ પતંગ, બેસિક અને સરળ ઉડાવવી।</p>
            <p class="price">₹55</p>
        </div>
        
        <div class="menu-item">
            <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBxMTEhUTExMWFRUVGBcXFxcYFxUWFxcXFxUXFxcXFRUYHSggGBolGxcVITEhJSkrLi4uFx8zODMtNygtLisBCgoKDg0OGxAQGjIlHx0tLS0tLS0tLS0tLy0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLf/AABEIAOEA4QMBIgACEQEDEQH/xAAbAAABBQEBAAAAAAAAAAAAAAACAAEDBAUGB//EAEUQAAIBAgMEBwUFBQUIAwAAAAECAAMRBCExEkFRYQUGInGBkbETQqHB8DJSctHhFDNigsIHI2NzsiQ0Q1OTo9LxFZKi/8QAGgEAAgMBAQAAAAAAAAAAAAAAAAECAwQFBv/EACsRAAICAQMCBQMFAQAAAAAAAAABAgMRBCExEkEFEyJRcTJh4TNSgZGhQv/aAAwDAQACEQMRAD8A68nO5kQMIm/LnIryJIMVCIRcHlIC0enAB6gMACGx3eUjtEMK3HdnIy3GFUfI+UgYxMAmqcvzkRMUAwAIyJzlCMGpbxiAEmAIjAZsjvNmNhqQilmsO4GIAjUtIw4P18pNhcA1WwBALbdhv7DFTYb72Ns9xmfiFamwD78wwzVh/Cd8b25F1IuARWkVOqDJqZ1gMhpMbnLf3yFKdnc3OeyddPtCw4DL4mWSOEhH227l9WgAYNo3tO4wWiAgA8REUEiIBmO6KPU+PH9IJEABBN8oV+UYxAwAfYHGKNsRRgdO7Zd8AVNxguc+UjvJiJtmPfO0Fd8a8QEzbpG1j3g924jOCHkZeABVjIhHNQcIBa4PH5RDHcgSK8YmMTEAi0Go0eT4bo8mzPkDovvN+Qldlsa1mTIykorLIaNFnyGg1O4fXCWMZhhSpPUUEvs22tGCk9oLwG/LPLlNOnRCgbraAbv15xMNrUZcOW+cqeulKaxwuxlle3suDFa/7TXQHtBmdGI+z2lBFxYg5ZGXcRh1qpsOOdsgQfvIdx4jQ75ndW8U1Y1ar2u1V1BAysDcXH8x+E2npXy0PD8pLW3t27diM5PqOTxWEqUD2s1JycaHkw908pJSr3E6VgDdWGRyNxu/iG8cxMPpPoU0+3SuU1K6so4g+8vPUTRp9Yp+mfJdXbnZkStB95u5fVpBRr8JIjdpu5fVpvNBIqx78POORkLRogAMV47RlEAGc5xBo0YmABWEF/hCAtBjAG0UPwigBuFogYDGPtZSbESloJeRsc5GWiAmVoqgkStnaC9S5gARgq0Bm3wDUtyiGSsYkQs1lBP1vO4ROqgB6zimvOwY8gDGbptFFqVJtn7zkU1PMs2Z8plu1HTtBZZVOzHBpYLAgG+RYbz9kd3Ey9kL2zO8mcdX60tp7VB/DSRqh8WYgeNpk43rK2garc8XWn/+RnOfLT22vqkzO4Sm8s9Cvc21PpFWcKD3G88tfpeodLC/FqxPmBYys/SDZ9ryNT1McdA/caofudr1I/3VSfedyfEgfKdJkcjruPH9Z5JhekKirk9v5qlvMflLlPpyv/zb/wAz+rraWXaNzm5JjnS28npxbc3nvEYAqcjcbt2f8J3H1nAUOtOJ5OeQV/MoZdw/XIrk9O3EA/0taZpaO1cbkPKkjoukOiFqXelZXvmNFY8CPdb4Gc8zFajKwIIC3ByIzabOG6xUKlrOFbg91J5G/wBoecu4vDU8Qo2snt2WGvn7y8pfTqZ1emxbE4WOO0jCRzJA0r4mi9Jtlx3EaEbrGHTq7p1IyUllGpPIbRERiYJMYDkRCJjpEo1jGK8AwjugNABX5xo148QjW2oRfLukQyhrU4yYBK9/ziYyCog3gZ74IA4CAFhfSROZHsg+7cncB6CVOsNN8PshkALrtC9jYXtmOPf8cxAM4JsRi1UXJ5ADMnkBvMysR03s5iyW39lnHdfsIe+55XmNtu7bKXYkbrkkHuzK/wD1WbnR3Ux3s1dtkfdFie77oHLPvma26EfqZXOa7mNV6XZmugJY+8bu5/nffyGzylnC9BYqt2mWwO+oT8Ac/Bp3OA6Ko0R2EA56se9jmZeWlta5Cc+euxtBFDt9kchhOpt/t1GI4LZV7tnMTYwvVXDp7m1+IkjyOU3+QiJtrMk77Jcsrdkn3KNLoqiulNR3KBIelaapRqsFHZRz5KZpazM6zNbCV/8ALb4i0jW25r5IpvJS6qYNTg6J2RcqDpxJI9Zo1ujKT/apoTvuoN4PVhNnCUB/hp/pBmgyyd8mrHj3HJvJzuL6rYdh+7CncRfLw0lB+qRK2pVmuNUqAOD3Ai1vCdewkLLY3GsUdTZHuNWSXc87xnQFVL7VG43tSJI8aZv6ASnhcTWpH+6c/h0/7bZE8lM9UBDd/r3zM6S6IpVMnQHnofMTTDW52mixXe6OZo9a9tfZ4mnfiyg3Heh7Xlf8pUZWG1SYOvI3I75Dj+rLg2UhxuV8iO5t3wHfOfxFGpRck7dN13Zq3g2jeItwmqmUOa3/AB+C2LXMTqabw9ZzmHx6tfbQE6llWxP4qfzXympQNMqCApHEAaTankuTNC0JcvGVadFM+yPIQxh1+6PIRjJr8ovrugNhlIFlHkJEaC67I8hGIlikPsV4DyEUQGuxjGIjhFaTAQqRjvtu+tYLcSbDj6ADeeUfDu5fYSkrMbBVdiEBuLPXKAmwFzsDUgcjKZ2xi8EJzS2R0+Ew1PDAVHIvptG9yTay001vn38pzfSHRNfFVi1dtlActNog56aUhyzbIXM3KdBabbbMa1e2yahAAUfdpIMqSfwjMjUmJrnNj4TLq9YsdEDPOz2K2BwFOiNmmoHE8+JO+Tlpl9P9PUsMva7TH7KDU8zwXn6zhcf1vxNQ9lhSXggF/Fjn5WmSnR23ersQUHI9QBAzOcMVLzxkdMYi9/2it/1H9LzW6M65YimbVD7Vd97BvBh85fLwyaWzyN1Hqe3wiUcZj9C9M0667SHvB1U8COM1wZzbK3B4ZW1gNjMTri1sFXP8H9QmxMTrp/uVfP3PQ3tHR+pH5Q48o0ugx/s9IcKaDyUS4ZW6MFqajcAB5ASyYrvrYpckZEjZrQ3M5vrD1mpYa4PbfcgOnAsfdHx5QrqlY8RQJNm1Ua2YhLiQRYzyjG9ccU5OywpjgoBPm15QXrLiwbiu3iFPqJvj4ZPG7RZ5TPY3A0OYMr4vCI67FRdtdx95fwmcD0R18cZV1DD7yZMO9TkfC3jO46O6Qp1UD02DK28fWvKZ7dNZS8/6JxcTnsX1VYN/dEOGPZU5eTe6fLuMJegKlNitQCm9r6kg/jAG42HtACDpmSFHVlNcgQwswIurDgRKjV6lJdkA1qAN/ZMSatHcTh6uuhOV+W/LZo9VFvpse/Ythb2ZzftSpKNkdRmDcZi6kZFdcx6yxTqXEt9KVMMEV0O2rXIAUCzCwb2iWtScC2a5EDQAC+QpIsb3XjpbkRuM6EpRTxk0KRfDEQy4PKVqdW8lTOBIPLjFD7PCPARaUmaFHo/Is52VAvYm2XEn3R4X5HQ18BVVHBZScwBYXO0cwFXVmyOQ010BI0cTgi92q9k3/dAjZF9Ntv8AiPbh2Re2epdklCDkyuc8GJhcMamYOWdntsgL/hqb2JFrt8gLbWEw6ouyotz3k8SeMmSmBDM4Fk3JmNyyCBKHTnSIw9FqpF7ZKOLHQfW4GaE4T+0nEm9GmNLM57/sr8Nrzk9LV5lqi+AisvBx+MxT1Xao5uzG5PoBwA0AkEeNaemSSWEahRRRQGXeh+kmoVQ63t7w+8v58J670fiRUUMDcEAgzxaendRqxOFTltDwDsB8LeU5XiVa6OsqtW2TpGa2kweu7WwVX+IbPiwIE3VE5vr03+yqONWmD3XJnJ0yzbH5KYfUjo8F9mTMZXwZykzmKxepifJgdbum/wBmpXX943ZQHjvY8h62E8mruWJZiSTmScyTzM6fr7itvFFN1NVXxYBifiB4Tlmne0VKrrT7s0VxwiBhAIkziRkTYWERSanV/pp8NU2tUa3tF4jiB94fHSZxEC0hOCksMi1k9vwmIDKGU3BAII0IOhlg5zkeoGMLYbZOtNivhYMP9VvCdcDPMX1+XNx9jNLZkFfCqylWAIOfjxHAzHq9GMl9jMH3bD4DTw0O6xybfMB1EjXfKIRm0ciRsnLyz03kX1F/Eb+dqlUt4zQ6UwSkjauhYf3dTLYL6bLkZqbaNbzFxKBwxuRa1RftU9Cde0i/IEg6qTmF7umcp1qTNkJZW4ftY8p/tQ4/CKXlh2nQroBe16tiL2sFW+lMXNgbC+82zvYWuOLnPX4Tn6Z+E0sJ0kDZamXBt3835zFrKpy9SeUuxRZU3ui4RBMlZSOY+tINgZymZWiIief/ANpFEipSfcUZfFWv/VPQikxetXRP7RQKj7anaTvAtbxBI8uEv0lirtTZKDwzygxoTKQSCLEGxB1BGoIjT0hqBjxWjRgOJ6j1Pwxp4amDqRtH+YlreF7eE4Pq30ScRVGXYUgsdx4L4+k9UC7IAE5HiVqwoIptl2Jdq05nrmT7LDLxxFO/xFvMidFVOR7pz/WkX/ZB/j0yPB1+U5uk/VRXD6jpKOgPKETI8MeyPKE5kJ/URfJ5V10QjGVb79kjmCi/MEeEwWne/wBoXRRZBXUXKDZf8N7g9wJPgeU4Geh0tinUsdjRB5QDmR+kJ4LGaSwEyMtJDDwuGZ3VEF2Y2A5xN4W4md3/AGdUSKLt96obdwVRfzuPCdoomb0NgxRpJSXPZFr8TqT4kk+M0gvGeX1VnmWOSMsnljkwYV5G1S3KZiIqltkqw2lbIqd/McDzmbWwpsqszMoypVQL1KZNtlKgGoyHI23EArZxGIAUuzBEGrH0UbzyE5vG9KvVulIGlTOp/wCI/wCI+6OQ/SdHQytUvRx39jRVGT4Na+J/5ieZ/wDKPOU/+BpfdXyEU6ubP3f5+TR5f3O4UxiNxhldDBMtZMt4PHGn2W7S/Efh/KaZS4DKbg6EfOYS55GS4TFNTbLNTqu48+R5zDqNIp+qPJTZWnwayvfI5GO6xdmoNpD+YPAwFqEZGcmScXhmRxwc91i6rU8QdsH2dX7wFw1su2N/frOJxvVbFUz+62xxQ7QPhr8J61sg6eUjImunXWVrHK+5KNjR4/T6ExLZChU8VI+Jymz0Z1Kqub1iKa8AQzHyyHxnobpaNLZ+JWNbLA3ayp0fgUoqERQqj6uTvMuHMd0B+MdWnOlJyeWVMiduyZg9ZWPtsCvF2J8PZ2+c26ujCR43oJqrUa20AtMXtY3IYp2l7svjNOji3PPsmTrW5dw32AecJzGpU9lFF723wajTNJ7kHyR1U2tdPz1nA9YOqDAl8OLrvp7x+A7xy1793fmCUltGonU8xJRk0eJ1qLKdlgVPAgg+RkRE9rxGFVsmUNyIB9ZVXoWgDcUaQPEU0B9J0l4pHG8S3zTynAdGVaxApoW4nRR3schO+6s9V1oDaY7VQjM7gPur+e+dMlEAaQWv3TLqNdKxYWyISsbHUARmqSN6gErs5IJJCqMySQAAN5JyE5+MkUsktStwzmb0j0mlI7LdurupA6cDVb3Ry1Pxmbj+nS10w1wN9YjM/wCWDoP4jnwtrKGEw1uZJzJzJO8k7zN9GhzvP+jTCnvInrGpWbbrNdvdGiqDuVd3frJkpwwksIvGdSMUlhGhLBX9nFL3sefxiksAa+zI7SRYJEmABEekbGxzhEZRIo1gAVOoyNdT+RHAia9GstUcGGo4fmJjj6MEOVN1NiJl1GmjavuVzgpGsyleY+tIYYEfOLB4wVRY5N8D+HnBq0SuY0+tROLOuUHiRklBoRy1kTi2Y0hq94j5iRKyP0MiBsbSRssxoYFVd8QEGJNvKdBhvsIhuMit8jpsMbefwmBWzt3j1nR0ay7VIlgApa9yL/u2v/pnW8NSxLJbV3MoHsqeV5DCDD2aAbhbyAtAnMsWHgrfI4+jEzWyGsEtuGv1rCUcPE/lKxDWtzJj6czB2ty+cWQgAjzlKrXktSoWyGfdMTpXplKJKIBVrcNUpn+MjVuQ8bS2uuU3hFkIOTwi1jcWlJdus1r/AGVGbvyVfnoLic3jMdUxB7XYpg3WmNORc+830JCKbOxqVWLud5+AA0A5CWKaTrUaaNe73ZrhWoiSmLZS1QSRqsmpm01JFhPsyUCAbQxwjAO0UbZigBsqI7jzgjWS7N5MCFojkO+SOmcBs4MARp8YBWTUxE3DSLAFYGa2B6Qv2XPa3HjyPAzKqCCvCUXUxtWGQlFSW5vVaAOYyMg2iMmyMiwmN0V8xubh38pdqjLMXHGcS6mVcsMyTraKxMjOXcYbKV0zEE27wZUVYIiMx3ictiHvjz/k+pVv6vjOpdrZndpzmfWohqxU5WpZH/pi806exRcvglF4NOmLKo5D0ivuH1zPKCSbkaW1O4DlxJhrpwHxMoluyI4yyGZ3xrX35REgSGo/ExdIEjVQMhIGIsWdgqDVibAd5lXpHpBKIvU1OaoPttzP3F5n9Jy+OxtXEOvtMlFyqC4VdBlxOf2jn3TXRpZWbvZGiuly3fBodI9ONUBp4e6U9GqHJ37t6L8e7SY9HDhdBLtNLDLdAtOrXXGCxE0pJLCBUWk65wVWSJLMDEBCUxAaxrwGWqRuLQhIqRku1ugBJ7OKBaKAjoFWEWjCDaSAfLjBCRmG6MTGMcqYLLEIrmAANmLSJZM7Z52iysYmBEs0MDXI7JzHpKAtLFCp+kqsrjOOJcEZJNbmhVS2kq1Pr9Oct1KlrX3gZeEouCzcBv5eE4FqUZNReTBPGcIiY7XhbuFz6m8ovT26rckHqtvPZtNWqtlYDcu15Z588pQoj++ccSg/7gHo3whWliXwJdy9SGQBzt9kxnqSd6edx4jjc+sFlDZ6W8+63GKO2xEgBJOQmD0r1hVSUoEO+hqWuineEHvtz0HPSZPWHpmrVUrTBSjmGXR2INv7w7h/CPG+kzMCRu/9chynR0+ni/VLf7G2ipY6mX6dAs205LMxuSTck8Sd8smnZltwb+mDRYSf3l7j6rOikXNthKmUiqLwljvkLHOSAjEJYxEYHLOAEt8o0DaMRaAydJMo8ZArQvaQAt5fRilT2pigI6wZxislUa8ZGxksAA6wGEMvBcwGBETlH2oib2gBXYQm08IT5SO+6IBAXPCa1GgEW+rcfkJkIRfPTlrNIY1Gy7QHPPw1mHWxslHEP5KLlJrCBKljff6frBDWAW9jbI8ySM/h5yT9voj3wO/KVa2JRjcMMs/gR87+AnKdM4/8szOqa7Fgm9jobFCOZU/OZKLeq4GoIIPc1/l8RL1PFJcDbU2JOoz1A36gGV6ap7Vm2hs8SwN8ybADwjjCSjLYSjJJ7GwtrC+8XsN+W8yGql8xrJKNVSNRvhA698gkQSwc1030Zt3r01uR+9S32h94LxtkRv79eYqYG9mpnXT8vrWelmnncZH1nL9Y+jhSD1lTaQjtpuud6jcD8Ne7RTZJSWDRTNqWxhYWrewIseE0FGa9zeomLQAAHasRmoO9TwYDM5zYR77NuB+U7mDdZHD2Jysr1JZLecrM0ZBDWuIDx7xa5QGRXiBjGMpiAsqY95EhkkAJrxSLaMaIR2Cki9/D9YZIOuRjNABzkwEyWgmSk7t0iIzgAJEG0mEhqnQQASjfAbZv9WjMZGWgMZ4laNeBtRYAhqKGvcdnW2UqlBa2dxexyzF8r5y7VGXKVzJdbLFfJIq7I3gxwg+7J2EYmHWx+dIr1aR90kHgCZJSxdYEXdiOZMO0ECVyjGXKRW5Z5S/odelK43jXhfK++8ixfSFWoNlmyz0FsvMxytpG6yKqgnnpRFdKecIp1KYI2dnK9wb5g8spMMtnx+UdVire73n0/SWN5JSl1MsZeMr1AbyRWtIalU3gRGvaNeNe8RMQAuM4L5WhGR1WjGS0zvkzctJUByhq9oATXije2EeIR2hjAb4doziSAbdFHAyjXgAL6GV6mss3+MrsuZgBCYNpNsyKo24QAAmBGaItAGMzWEApvhOYCmAgLZwGkjiRgRDGjEwmMiYwEJxeBCvBJjAi2ZHiD9nv+Rkpa0ixei/i/paLACvIX1hGCRnAY0cmAWivAY4PGBUFo8BmgAlMIwI4MQB3jwLxQA9DGognfFFJiG3CC8UUAGXSRtrHigIgfSQGKKIYxkLaRRRAMYMUUAGG/wAPUwBviijEwN8CrFFACOMY8Ua4AjEDFaDv/paNFEBGY1TWKKJDId8KKKNDBEjeKKDBCTQwliikQJIoooET/9k=" alt="ચંદ ચીલ પતંગની ઇમેજ">
            <h2>ચંદ ચીલ</h2>
            <p>ચંદ આકારની ચીલ પતંગ, ડેકોરેટિવ અને સુંદર।</p>
            <p class="price">₹60</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="34 પંજાબી પતંગની ઇમેજ">
            <h2>34 પંજાબી</h2>
            <p>પંજાબી સ્ટાઇલની 34 ઇંચની પતંગ, મજબૂત અને યુદ્ધ માટે।</p>
            <p class="price">₹500</p>
        </div>
        
        <div class="menu-item">
            <img src="data:image/jpeg;base64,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" alt="42 રાજવાડી પતંગની ઇમેજ">
            <h2>42 રાજવાડી</h2>
            <p>રાજવાડી ડિઝાઇનની 42 ઇંચની પતંગ, રોયલ અને ટકાઉ।</p>
            <p class="price">₹550</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="30 પાન ટોપી ચીલ પતંગની ઇમેજ">
            <h2>30 પાન ટોપી ચીલ</h2>
            <p>પાન ટોપી જેવી 30 ઇંચની ચીલ પતંગ, યુનિક શેप।</p>
            <p class="price">₹75</p>
        </div>
        
        <div class="menu-item">
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSmbDztR_k0BXERIqvYjMmFPhnmb1ub-0imaw&s" alt="34 ચંદ ચપટ પતંગની ઇમેજ">
            <h2>34 ચંદ ચપટ</h2>
            <p>ચંદ આકારની 34 ઇંચની ચપટ પતંગ, મજબૂત અને રંગીન।</p>
            <p class="price">₹150</p>
        </div>
        
        <div class="menu-item">
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR4bOz_Boj_RW_7wM3mVn2TWp-7wQsqwfVufQ&s" alt="30 કલર ચપટ પતંગની ઇમેજ">
            <h2>30 કલર ચપટ</h2>
            <p>રંગીન 30 ઇંચની ચપટ પતંગ, બાળકો માટે આદર્શ।</p>
            <p class="price">₹120</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="ઈગલ પતંગની ઇમેજ">
            <h2>ઈગલ</h2>
            <p>ગરુડ જેવી ઈગલ પતંગ, ઊંચાઈ સુધી ઉડતી છે।</p>
            <p class="price">₹350</p>
        </div>
        
        <div class="menu-item">
            <img src="data:image/jpeg;base64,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" alt="રોકેટ પતંગની ઇમેજ">
            <h2>રોકેટ</h2>
            <p>રોકેટ આકારની પતંગ, એક્સાઇટિંગ અને ફાસ્ટ ઉડાવવી।</p>
            <p class="price">₹50</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="ચંદ ચપટ પતંગની ઇમેજ">
            <h2>ચંદ ચપટ</h2>
            <p>ચંદ આકારની ચપટ પતંગ, સુંદર અને ટ્રેડિશનલ।</p>
            <p class="price">₹120</p>
        </div>
        
        <div class="menu-item">
            <img src="data:image/jpeg;base64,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" alt="પ્લેન બરેલી અર્ધિપા પતંગની ઇમેજ">
            <h2>પ્લેન બરેલી અર્ધિપા</h2>
            <p>બરેલી સ્ટાઇલની સાદી અર્ધિપા પતંગ, મજબૂત।</p>
            <p class="price">₹80</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="મંજોલા પતંગની ઇમેજ">
            <h2>મંજોલા</h2>
            <p>મંજોલા પતંગ, ટ્રેડિશનલ ગુજરાતી ડિઝાઇન।</p>
            <p class="price">₹70</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="બરેલી અર્ધિપા પતંગની ઇમેજ">
            <h2>બરેલી અર્ધિપા</h2>
            <p>બરેલી સ્ટાઇલની અર્ધિપા પતંગ, યુદ્ધ માટે બેસ્ટ।</p>
            <p class="price">₹80</p>
        </div>
        
        <div class="menu-item">
            <img src="" alt="બરેલી અંગૂર પતંગની ઇમેજ">
            <h2>બરેલી અંગૂર</h2>
            <p>બરેલી સ્ટાઇલની અંગૂર પતંગ, રંગીન અને મજેદાર।</p>
            <p class="price">₹60</p>
        </div>
    </div>
</body>
</html>
