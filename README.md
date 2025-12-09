from sympy import Matrix

def read_matrix():
    print("[Input] Enter the matrix:")
    s = int(input("Numbers of rows: "))
    c = int(input("Numbers of columns: "))
    print("Enter each row (numbers separated by spaces):")
    rows = []
    for i in range(s):
        row = input(f"Row {i+1}: ").split()
        row = list(map(float, row))
        rows.append(row)
    return Matrix(rows)

def menu():
    print("------ Linear Algebra Tool -------")
    print("1] REF?")
    print("2] RREF?")
    print("3] Matrix Operation?")
    print("4] Determinant?")
    print("5] Cramer's Rule?")
    print("6] Linear Independence Check?")
    print("7] Basis & Dimension?")
    print("8] Eigenvalues & Eigenvectors?")
    print("9] Diagonalization?")
    print("0] Exit?")

def matrix_ops():
    print("--- Matrix Operations ---")
    print("1] A + B")
    print("2] A - B")
    print("3] k * A")
    print("4] A × B")
    choice = input("CHoose: ")

    if choice in ["1", "2", "4"]:
        A = read_matrix()
        B = read_matrix()
        if choice == "1":
            print(A + B)
        elif choice == "2":
            print(A - B)
        else:
            print(A * B)
    else:
        A = read_matrix()
        k = float(input("K = "))
        print(k * A)

def cramers_rule():
    print("--- Cramer's Rule ---")
    A = read_matrix()

    b = input("Enter vector b: ").split()
    b = list(map(float, b))
    b = Matrix(b).reshape(len(b), 1)

    sol = A.solve(b)
    print("Solution:", sol)



def diagonalize():
    print("--- Diagonalization ---")
    A = read_matrix()
    try:
        S, D = A.diagonalize()
        print("S =")
        print(S)
        print("D =")
        print(D)
    except:
        print("Matrix is NOT diagonalizable.")

def main():
    while True:
        menu()
        op = input("Choose: ")

        if op == "1":
            print(read_matrix().echelon_form())

        elif op == "2":
            print(read_matrix().rref()[0])

        elif op == "3":
            matrix_ops()

        elif op == "4":
            print(read_matrix().det())

        elif op == "5":
            cramers_rule()

        elif op == "6":
            print("Rank =", read_matrix().rank())

        elif op == "7":
            A = read_matrix()
            print("Row space:", A.rowspace())
            print("Column space:", A.columnspace())
            print("Dimension:", A.rank())

        elif op == "8":
            A = read_matrix()
            print("Eigenvalues:", A.eigenvals())
            print("Eigenvectors:", A.eigenvects())

        elif op == "9":
            diagonalize()

        elif op == "0":
            print("Exiting...")
            break

        else:
            print("Invalid choice!")

main() 
# python-code
from sympy import symbols, Function, Eq, dsolve, diff

x = symbols('x')
y = Function('y')

def main():
    print("---ODE Solver---")
    print("Write the equation using y(x) and diff()")
    print("Example first order:  diff(y(x), x) + y(x)")
    print("Example second order: diff(y(x), x, 2) + 3*diff(y(x), x) + y(x)")

    eq_str = input("Equation: ")

    # Turn input into equation = 0
    eq = Eq(eval(eq_str), 0)

    print("Solution:")
    print(dsolve(eq))

main()
