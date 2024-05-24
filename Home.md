% Define the Alpine 2 Function and its gradient
alpine_2_function = @(x) prod(sqrt(x) .* sin(x));
grad_f = @(x) (1/2) * x.^(-1/2) .* sin(x) + sqrt(x) .* cos(x);

% Initial point
x0 = rand(2, 1) * 10;

% Error tolerance
epsilon = 1e-4;

% Newton-Raphson algorithm
x = x0;
grad = grad_f(x);
iterations_nr = 0;

while norm(grad) > epsilon
    H = diag(1./(4*sqrt(x)) .* sin(x) - (1./2) .* cos(x) + sqrt(x) .* (-sin(x)));
    x = x - H\grad;
    grad = grad_f(x);
    iterations_nr = iterations_nr + 1;
end

disp(['Newton-Raphson result: ', num2str(x')])
disp(['Number of iterations: ', num2str(iterations_nr)])
