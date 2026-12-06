# EXP 1 A : COMPUTATION OF DFT USING DIRECT AND FFT

# AIM: 

# To Obtain DFT and FFT of a given sequence in SCILAB. 

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

1. Direct Method


clc;

clear;

clf;

// ---- Fixed Input ----
x = [1 2 3 4];   // change this as needed

N = length(x);

// ---- DFT computation ----

X = zeros(1, N);


for k = 0:N-1

    for n = 0:N-1
    
        X(k+1) = X(k+1) + x(n+1) * exp(-%i*2*%pi*k*n/N);
        
    end
    
end

// ---- Magnitude and Phase ----

mag = abs(X);

ph = atan(imag(X), real(X));

// ---- Display ----

disp("Input x(n):"), disp(x);

disp("DFT X(k):"), disp(X);

disp("Magnitude:"), disp(mag);

disp("Phase:"), disp(ph);


// ---- Plot ----

k = 0:N-1;


subplot(2,1,1);

plot2d3(k, mag);

title("Magnitude Spectrum");

xlabel("k"); ylabel("|X(k)|");


subplot(2,1,2);

plot2d3(k, ph);

title("Phase Spectrum");

xlabel("k"); ylabel("Phase (rad)");

2. FFT method 

clc;

clear;

close;

// Input sequence

xn = [1 2 3 4 4 3 2 1];

N = length(xn);

n = 0:N-1;

// FFT

Xk = fft(xn);

// Magnitude and Phase

mag = abs(Xk);

ph = atan(imag(Xk), real(Xk));   // phase

// IFFT

y = ifft(Xk);

subplot(2,2,2);

plot2d3(n, mag);

title('Magnitude Spectrum');

xlabel('k'); ylabel('Magnitude');


subplot(2,2,3);

plot2d3(n, ph);

title('Phase Spectrum');

xlabel('k'); ylabel('Phase (radians)');



# OUTPUT: 

Direct Method :


<img width="1908" height="1010" alt="image" src="https://github.com/user-attachments/assets/5c4db685-8a5c-48a3-ba03-897885cc02ba" />

FFT Method :


<img width="756" height="707" alt="image" src="https://github.com/user-attachments/assets/172c5d45-38f9-473f-80f5-99edfc8f6973" />

# RESULT: 
Thus, the DFT and FFT of a given sequence in SCILAB is executed and the output is verified 

