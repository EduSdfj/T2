# T2
Examen An. De Algor. y Estrategias


import random


def gen_mat(n):
    mat = []
    for i in range(n):
        fil = []
        for j in range(n):
            fil.append(random.randint(99, 999))
        mat.append(fil)
    return mat


def ver_mat(mat):
    for fil in mat:
        print(" ".join(f"{x:3d}" for x in fil))


def es_mul(x):
    return x % 5 == 0 or x % 7 == 0


def cnt_dyv(mat, fi, ff, ci, cf):
    # fi, ff = filas; ci, cf = columnas
    # cuando queda un solo dato, ya no se divide mas
    if fi >= ff or ci >= cf:
        return 0

    if ff - fi == 1 and cf - ci == 1:
        x = mat[fi][ci]
        return 1 if es_mul(x) else 0

    fm = (fi + ff) // 2
    cm = (ci + cf) // 2

    # se divide en 4 partes y luego se juntan los conteos
    a = cnt_dyv(mat, fi, fm, ci, cm)
    b = cnt_dyv(mat, fi, fm, cm, cf)
    c = cnt_dyv(mat, fm, ff, ci, cm)
    d = cnt_dyv(mat, fm, ff, cm, cf)

    return a + b + c + d


def main():
    n = int(input("Ingrese el tamaño de la matriz N x N: "))

    mat = gen_mat(n)

    print("\nMatriz generada:")
    ver_mat(mat)

    cnt = cnt_dyv(mat, 0, n, 0, n)
    print("\nCantidad de numeros multiplos de 5 o 7:", cnt)


if __name__ == "__main__":
    main()
