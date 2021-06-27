-- phpMyAdmin SQL Dump
-- version 5.1.0
-- https://www.phpmyadmin.net/
--
-- Servidor: 127.0.0.1
-- Tiempo de generación: 27-06-2021 a las 02:56:58
-- Versión del servidor: 10.4.18-MariaDB
-- Versión de PHP: 8.0.3

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Base de datos: `practicas`
--

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `alumno`
--

CREATE TABLE `alumno` (
  `id_alumno` int(11) NOT NULL,
  `nombre` varchar(100) NOT NULL,
  `correo_ins` varchar(50) NOT NULL,
  `correo_per` varchar(50) NOT NULL,
  `password` varchar(255) NOT NULL,
  `matricula` varchar(50) NOT NULL,
  `nbe_carrera` varchar(50) NOT NULL,
  `cod_carrera` varchar(50) NOT NULL,
  `rut` varchar(50) NOT NULL,
  `sexo` varchar(50) NOT NULL,
  `fecha_nac` varchar(50) NOT NULL,
  `plan` int(3) NOT NULL,
  `via_ingreso` varchar(50) NOT NULL,
  `anho_ingreso` int(4) NOT NULL,
  `sit_actual` varchar(50) NOT NULL,
  `sit_actual_anho` varchar(50) NOT NULL,
  `sit_actual_periodo` varchar(50) NOT NULL,
  `regular` varchar(50) NOT NULL,
  `comuna_origen` varchar(50) NOT NULL,
  `region` varchar(50) NOT NULL,
  `nivel` int(5) NOT NULL,
  `porc_avance` int(3) NOT NULL,
  `ult_punt_prio` int(11) NOT NULL,
  `al_dia` varchar(5) NOT NULL,
  `nivel_99_aprobado` varchar(5) NOT NULL,
  `refCarrera` int(11) NOT NULL,
  `estado_alumno` smallint(1) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `alumno`
--

INSERT INTO `alumno` (`id_alumno`, `nombre`, `correo_ins`, `correo_per`, `password`, `matricula`, `nbe_carrera`, `cod_carrera`, `rut`, `sexo`, `fecha_nac`, `plan`, `via_ingreso`, `anho_ingreso`, `sit_actual`, `sit_actual_anho`, `sit_actual_periodo`, `regular`, `comuna_origen`, `region`, `nivel`, `porc_avance`, `ult_punt_prio`, `al_dia`, `nivel_99_aprobado`, `refCarrera`, `estado_alumno`) VALUES
(1, 'Jenny Ulloa', 'julloa16@alumnos.utalca.cl', 'jenny@gmail.com', '123456', '2016407020', 'INGENIERIA CIVIL EN COMPUTACIÓN', '3407', '9999999', 'M', '17/08/1982', 3, 'VIA PSU', 2000, 'TITULADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 1, 1),
(2, 'Jaime Valenzuela', 'jvalenzuela16@alumnos.utalca.cl', 'jv@gmail.com', '123456', '2016407021', 'INGENIERIA CIVIL EN COMPUTACIÓN', '3407', '9999999', 'M', '17/08/1982', 3, 'VIA PSU', 2000, 'TITULADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 1, 1),
(3, 'Camilo Villalobos', 'cvillalobos16@alumnos.utalca.cl', 'cvs@gmail.com', '123456', '2016407014', 'INGENIERIA CIVIL EN COMPUTACIÓN', '3407', '9999999', 'M', '17/08/1982', 3, 'VIA PSU', 2000, 'TITULADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 1, 1),
(4, 'Catalina Urzúa', 'curzua16@alumnos.utalca.cl', 'cu@gmail.com', '123456', '2016407015', 'INGENIERIA CIVIL EN COMPUTACIÓN', '3407', '9999999', 'F', '17/08/1982', 3, 'VIA PSU', 2000, 'TITULADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 1, 1),
(5, 'Juan Juanes', 'jjuanes12@alumnos.utalca.cl', 'jajuan@gmail.com', '123456', '2012407020', 'INGENIERIA CIVIL EN MINAS', '5218', '17954845', 'M', '15/08/1992', 3, 'VIA PSU', 2012, 'TITULADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 1, 1),
(6, 'Rodrigo Rodrigez', 'rrodriguez13@alumnos.utalca.cl', 'rorodri@gmail.com', '123456', '2013407024', 'INGENIERIA CIVIL INDUSTRIAL', '3541', '18054845', 'M', '15/08/1994', 3, 'VIA PSU', 2013, 'TITULADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 3, 1),
(7, 'Gonzalo Gonzales', 'ggonzales16@alumnos.utalca.cl', 'gogonza@gmail.com', '123456', '2016452023', 'INGENIERIA CIVIL EN OBRAS CIVILES', '6584', '1925457', 'M', '15/08/1997', 3, 'VIA PSU', 2017, 'TITULADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 4, 1),
(8, 'Fernando Fernandez', 'ffernandez18@alumnos.utalca.cl', 'fefefafo@gmail.com', '123456', '2018407025', 'INGENIERIA CIVIL EN COMPUTACION', '5874', '20054845', 'M', '15/08/1999', 3, 'VIA PSU', 2018, 'TITULADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 2, 1),
(9, 'Valeria Ortiz', 'vortiz18@alumnos.utalca.cl', 'ortives@gmail.com', '123456', '2012407026', 'INGENIERIA CIVIL EN MINAS', '5218', '17954845', 'M', '15/08/1992', 3, 'VIA PSU', 2012, 'PREGRADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 1, 1),
(10, 'James Fuentes', 'jfuentes16@alumnos.utalca.cl', 'jamesking@gmail.com', '123456', '2013407027', 'INGENIERIA CIVIL INDUSTRIAL', '3541', '18054845', 'M', '15/08/1994', 3, 'VIA PSU', 2013, 'PREGRADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 3, 1),
(11, 'Fernando Lara', 'flara20@alumnos.utalca.cl', 'f2020lara@gmail.com', '123456', '2016452028', 'INGENIERIA CIVIL EN OBRAS CIVILES', '6584', '1925457', 'M', '15/08/1997', 3, 'VIA PSU', 2017, 'PREGRADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 4, 1),
(12, 'Cristina Rivas', 'crivas15@alumnos.utalca.cl', 'criv4i@gmail.com', '123456', '2018407029', 'INGENIERIA CIVIL EN COMPUTACION', '5874', '20054845', 'M', '15/08/1999', 3, 'VIA PSU', 2018, 'PREGRADO', '2009', '1', 'N', 'TALCA', '7', 99, 100, 0, 'N', 'S', 2, 1);

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `carrera`
--

CREATE TABLE `carrera` (
  `id_carrera` int(11) NOT NULL,
  `nombre` varchar(255) NOT NULL,
  `extension` int(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `carrera`
--

INSERT INTO `carrera` (`id_carrera`, `nombre`, `extension`) VALUES
(1, 'INGENIERÍA CIVIL EN MINAS', 14),
(2, 'INGENIERÍA CIVIL EN COMPUTACIÓN', 14),
(3, 'INGENIERÍA CIVIL INDUSTRIAL', 21),
(4, 'INGENIERÍA CIVIL EN OBRAS CIVILES', 21);

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `documento`
--

CREATE TABLE `documento` (
  `id_documento` int(11) NOT NULL,
  `etapa` varchar(25) NOT NULL,
  `nombre` varchar(100) NOT NULL,
  `requerido` int(1) NOT NULL,
  `link` varchar(100) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `documento`
--

INSERT INTO `documento` (`id_documento`, `etapa`, `nombre`, `requerido`, `link`) VALUES
(1, 'Inscripción', 'Formulario de Inscripción', 1, ''),
(2, 'Inscripción', 'Carta Presentación', 0, ''),
(3, 'Inscripción', 'Currículo Plan 16', 0, ''),
(4, 'Inscripción', 'Consentimiento informado para la realización de Prácticas en el contexto de Covid-19', 1, ''),
(5, 'Inscripción', 'Protocolo de prevención y manejo de sospecha de Covid-19', 0, ''),
(6, 'Inscripción', 'Formulario Extraordinario', 1, '');

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `gestiona`
--

CREATE TABLE `gestiona` (
  `id_gestiona` int(11) NOT NULL,
  `fecha` date NOT NULL,
  `accion` varchar(50) NOT NULL,
  `refAlumno` int(11) NOT NULL,
  `refInstDoc` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `instancia_documento`
--

CREATE TABLE `instancia_documento` (
  `id_instancia_documento` int(11) NOT NULL,
  `comentario` varchar(255) NOT NULL,
  `numero_practica` int(11) NOT NULL,
  `nombre` varchar(50) NOT NULL,
  `requerido` int(11) NOT NULL,
  `refDocumento` int(11) NOT NULL,
  `refAlumno` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `instancia_documento`
--

INSERT INTO `instancia_documento` (`id_instancia_documento`, `comentario`, `numero_practica`, `nombre`, `requerido`, `refDocumento`, `refAlumno`) VALUES
(1, '', 1, 'Formulario de Inscripción', 1, 1, 4),
(2, '', 1, 'Carta Presentación', 0, 2, 4),
(3, '', 1, 'Currículo Plan 16', 0, 3, 4),
(4, '', 1, 'Consentimiento informado para la realización de Pr', 1, 4, 4),
(5, '', 1, 'Protocolo de prevención y manejo de sospecha de Co', 0, 5, 4),
(6, '', 1, 'Formulario de Inscripción', 1, 1, 7),
(7, '', 1, 'Carta Presentación', 0, 2, 7),
(8, '', 1, 'Currículo Plan 16', 0, 3, 7),
(9, '', 1, 'Consentimiento informado para la realización de Pr', 1, 4, 7),
(10, '', 1, 'Protocolo de prevención y manejo de sospecha de Co', 0, 5, 7),
(11, '', 1, 'Formulario de Inscripción', 1, 1, 1),
(12, '', 1, 'Carta Presentación', 0, 2, 1),
(13, '', 1, 'Currículo Plan 16', 0, 3, 1),
(14, '', 1, 'Consentimiento informado para la realización de Pr', 1, 4, 1),
(15, '', 1, 'Protocolo de prevención y manejo de sospecha de Co', 0, 5, 1),
(16, '', 1, 'Formulario de Inscripción', 1, 1, 6),
(17, '', 1, 'Carta Presentación', 0, 2, 6),
(18, '', 1, 'Currículo Plan 16', 0, 3, 6),
(19, '', 1, 'Consentimiento informado para la realización de Pr', 1, 4, 6),
(20, '', 1, 'Protocolo de prevención y manejo de sospecha de Co', 0, 5, 6),
(21, '', 1, 'Formulario de Inscripción', 1, 1, 9),
(22, '', 1, 'Carta Presentación', 0, 2, 9),
(23, '', 1, 'Currículo Plan 16', 0, 3, 9),
(24, '', 1, 'Consentimiento informado para la realización de Pr', 1, 4, 9),
(25, '', 1, 'Protocolo de prevención y manejo de sospecha de Co', 0, 5, 9),
(26, '', 1, 'Formulario de Inscripción', 1, 1, 12),
(27, '', 1, 'Carta Presentación', 0, 2, 12),
(28, '', 1, 'Currículo Plan 16', 0, 3, 12),
(29, '', 1, 'Consentimiento informado para la realización de Pr', 1, 4, 12),
(30, '', 1, 'Protocolo de prevención y manejo de sospecha de Co', 0, 5, 12);

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `practica`
--

CREATE TABLE `practica` (
  `id_practica` int(11) NOT NULL,
  `etapa` varchar(20) NOT NULL,
  `estado` varchar(20) NOT NULL,
  `numero` int(1) NOT NULL,
  `fecha_solicitud` datetime NOT NULL DEFAULT current_timestamp(),
  `fecha_inicio` date DEFAULT NULL,
  `fecha_termino` date DEFAULT NULL,
  `empresa` varchar(50) DEFAULT NULL,
  `rut_empresa` varchar(13) NOT NULL DEFAULT '',
  `supervisor` varchar(100) DEFAULT NULL,
  `email_supervisor` varchar(50) NOT NULL DEFAULT '',
  `telefono_supervisor` int(9) NOT NULL,
  `region` varchar(50) NOT NULL DEFAULT '',
  `comuna` varchar(50) NOT NULL DEFAULT '',
  `nombre_contacto` varchar(50) NOT NULL DEFAULT '',
  `telefono_contacto` int(9) NOT NULL,
  `evaluacion_uni` float DEFAULT NULL,
  `evaluacion_empresa` float DEFAULT NULL,
  `refAlumno` int(11) NOT NULL,
  `activa` tinyint(1) NOT NULL DEFAULT 1
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `practica`
--

INSERT INTO `practica` (`id_practica`, `etapa`, `estado`, `numero`, `fecha_solicitud`, `fecha_inicio`, `fecha_termino`, `empresa`, `rut_empresa`, `supervisor`, `email_supervisor`, `telefono_supervisor`, `region`, `comuna`, `nombre_contacto`, `telefono_contacto`, `evaluacion_uni`, `evaluacion_empresa`, `refAlumno`, `activa`) VALUES
(1, 'Evaluación', 'Pendiente', 1, '2021-06-26 20:34:18', '2021-06-30', '2021-08-30', 'Radio Tech', '', 'Carlos Urzúa', '', 0, '', '', '', 0, 0, 0, 1, 1),
(5, 'Inscripción', 'Por inscribir', 1, '2021-06-26 20:34:18', '0000-00-00', '0000-00-00', '', '', '', '', 0, '', '', '', 0, 0, 0, 3, 1),
(16, 'Cursando', 'Cursando', 1, '2021-06-26 20:34:18', '2021-06-09', '2021-06-16', 'sadsadsd', '', 'asdasd', '', 0, '', '', '', 0, 0, 0, 4, 1),
(17, 'Inscripción', 'Por inscribir', 1, '2021-06-26 20:34:18', '0000-00-00', '0000-00-00', '', '', '', '', 0, '', '', '', 0, 0, 0, 6, 1),
(18, 'Inscripción', 'Por inscribir', 1, '2021-06-26 20:34:18', '2021-06-16', '2021-08-16', 'Errol Tech ', '', 'Fernando Vargas', '', 0, '', '', '', 0, 0, 0, 7, 1),
(20, 'Cursando', 'Cursando', 1, '2021-06-26 20:34:18', '2021-06-18', '2021-08-18', 'Tecno Life', '', 'Fernando Vargas', '', 0, '', '', '', 0, 0, 0, 9, 1),
(22, 'Inscripción', 'Por inscribir', 1, '2021-06-26 20:34:18', '0000-00-00', '0000-00-00', '', '', '', '', 0, '', '', '', 0, 0, 0, 12, 1),
(23, 'Solicitud', 'Pendiente', 1, '2021-06-26 20:34:18', '0000-00-00', '0000-00-00', '', '', '', '', 0, '', '', '', 0, 0, 0, 10, 1);

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `revisa`
--

CREATE TABLE `revisa` (
  `id_revisa` int(11) NOT NULL,
  `fecha` date NOT NULL,
  `detalle` varchar(100) DEFAULT NULL,
  `refUsuario` int(11) NOT NULL,
  `refPrac` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `usuario`
--

CREATE TABLE `usuario` (
  `id_usuario` int(11) NOT NULL,
  `nombre` varchar(50) NOT NULL,
  `apellido` varchar(50) NOT NULL,
  `email` varchar(50) NOT NULL,
  `password` varchar(255) NOT NULL,
  `tipo` int(1) NOT NULL,
  `permisos` int(11) NOT NULL,
  `estado` smallint(1) NOT NULL,
  `refCarrera` int(11) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Volcado de datos para la tabla `usuario`
--

INSERT INTO `usuario` (`id_usuario`, `nombre`, `apellido`, `email`, `password`, `tipo`, `permisos`, `estado`, `refCarrera`) VALUES
(1, 'Verónica', 'Fuentes', 'vfuentes@utalca.cl', '123456', 1, 0, 1, 1),
(2, 'Jaime', 'Hormazabal', 'jhormazabal@utalca.cl', '123456', 2, 0, 1, 1),
(3, 'Raúl', 'Vera', 'rvera@utalca.cl', '123456', 1, 0, 1, 2),
(4, 'Tomás', 'Prieto', 'tprieto@utalca.cl', '123456', 2, 0, 1, 2),
(10, 'Caroline', 'Prater', 'cprater_test@utalca.cl', '123456', 0, 1, 1, NULL);

--
-- Índices para tablas volcadas
--

--
-- Indices de la tabla `alumno`
--
ALTER TABLE `alumno`
  ADD PRIMARY KEY (`id_alumno`),
  ADD KEY `fk_refcarrera` (`refCarrera`);

--
-- Indices de la tabla `carrera`
--
ALTER TABLE `carrera`
  ADD PRIMARY KEY (`id_carrera`);

--
-- Indices de la tabla `documento`
--
ALTER TABLE `documento`
  ADD PRIMARY KEY (`id_documento`);

--
-- Indices de la tabla `gestiona`
--
ALTER TABLE `gestiona`
  ADD PRIMARY KEY (`id_gestiona`),
  ADD KEY `fk_refGestionaAlumno` (`refAlumno`),
  ADD KEY `fk_refGestionaInstDoc` (`refInstDoc`);

--
-- Indices de la tabla `instancia_documento`
--
ALTER TABLE `instancia_documento`
  ADD PRIMARY KEY (`id_instancia_documento`),
  ADD KEY `fk_refInstDocumento` (`refDocumento`),
  ADD KEY `fk_refAlumno` (`refAlumno`);

--
-- Indices de la tabla `practica`
--
ALTER TABLE `practica`
  ADD PRIMARY KEY (`id_practica`),
  ADD KEY `fk_refPracticaAlumno` (`refAlumno`);

--
-- Indices de la tabla `revisa`
--
ALTER TABLE `revisa`
  ADD PRIMARY KEY (`id_revisa`),
  ADD KEY `fk_refRevisaUsuario` (`refUsuario`),
  ADD KEY `fk_refRevisaPrac` (`refPrac`);

--
-- Indices de la tabla `usuario`
--
ALTER TABLE `usuario`
  ADD PRIMARY KEY (`id_usuario`),
  ADD KEY `fk_refUsuarioCarrera` (`refCarrera`);

--
-- AUTO_INCREMENT de las tablas volcadas
--

--
-- AUTO_INCREMENT de la tabla `alumno`
--
ALTER TABLE `alumno`
  MODIFY `id_alumno` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=17;

--
-- AUTO_INCREMENT de la tabla `carrera`
--
ALTER TABLE `carrera`
  MODIFY `id_carrera` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=5;

--
-- AUTO_INCREMENT de la tabla `documento`
--
ALTER TABLE `documento`
  MODIFY `id_documento` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=7;

--
-- AUTO_INCREMENT de la tabla `gestiona`
--
ALTER TABLE `gestiona`
  MODIFY `id_gestiona` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT de la tabla `instancia_documento`
--
ALTER TABLE `instancia_documento`
  MODIFY `id_instancia_documento` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=31;

--
-- AUTO_INCREMENT de la tabla `practica`
--
ALTER TABLE `practica`
  MODIFY `id_practica` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=24;

--
-- AUTO_INCREMENT de la tabla `revisa`
--
ALTER TABLE `revisa`
  MODIFY `id_revisa` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT de la tabla `usuario`
--
ALTER TABLE `usuario`
  MODIFY `id_usuario` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=11;

--
-- Restricciones para tablas volcadas
--

--
-- Filtros para la tabla `alumno`
--
ALTER TABLE `alumno`
  ADD CONSTRAINT `fk_refcarrera` FOREIGN KEY (`refCarrera`) REFERENCES `carrera` (`id_carrera`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Filtros para la tabla `gestiona`
--
ALTER TABLE `gestiona`
  ADD CONSTRAINT `fk_refGestionaAlumno` FOREIGN KEY (`refAlumno`) REFERENCES `alumno` (`id_alumno`) ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT `fk_refGestionaInstDoc` FOREIGN KEY (`refInstDoc`) REFERENCES `instancia_documento` (`id_instancia_documento`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Filtros para la tabla `instancia_documento`
--
ALTER TABLE `instancia_documento`
  ADD CONSTRAINT `fk_refAlumno` FOREIGN KEY (`refAlumno`) REFERENCES `alumno` (`id_alumno`) ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT `fk_refInstDocumento` FOREIGN KEY (`refDocumento`) REFERENCES `documento` (`id_documento`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Filtros para la tabla `practica`
--
ALTER TABLE `practica`
  ADD CONSTRAINT `fk_refPracticaAlumno` FOREIGN KEY (`refAlumno`) REFERENCES `alumno` (`id_alumno`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Filtros para la tabla `revisa`
--
ALTER TABLE `revisa`
  ADD CONSTRAINT `fk_refRevisaPrac` FOREIGN KEY (`refPrac`) REFERENCES `practica` (`id_practica`) ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT `fk_refRevisaUsuario` FOREIGN KEY (`refUsuario`) REFERENCES `usuario` (`id_usuario`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Filtros para la tabla `usuario`
--
ALTER TABLE `usuario`
  ADD CONSTRAINT `fk_refUsuarioCarrera` FOREIGN KEY (`refCarrera`) REFERENCES `carrera` (`id_carrera`) ON DELETE CASCADE ON UPDATE CASCADE;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
practicas26062021.sql
18 KB