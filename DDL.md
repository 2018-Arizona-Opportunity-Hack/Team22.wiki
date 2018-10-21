-- phpMyAdmin SQL Dump
-- version 4.7.9
-- https://www.phpmyadmin.net/
--
-- Host: localhost:3306
-- Generation Time: Oct 21, 2018 at 07:23 PM
-- Server version: 10.2.17-MariaDB
-- PHP Version: 7.1.22

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `u425692621_table`
--

-- --------------------------------------------------------

--
-- Table structure for table `assetsgiven`
--

CREATE TABLE `assetsgiven` (
  `ID` int(11) NOT NULL,
  `DONOR_NAME` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `CATEGORY` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `ITEM_NAME` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `ITEM_SIZE` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `DESCRIPTION` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `QUANTITY` int(11) NOT NULL,
  `INDIVIDUAL_COST` double NOT NULL,
  `TOTAL_SIZE` double NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

--
-- Table structure for table `disastervets`
--

CREATE TABLE `disastervets` (
  `ID` int(11) NOT NULL,
  `DONOR_NAME` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `CATEGORY` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `ITME_NAME` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `ITME_SIZE` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `DESCRIPTION` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `QUANTITY` int(11) NOT NULL,
  `INDIVIDUAL_COST` double NOT NULL,
  `TOTAL_COST` double NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

--
-- Table structure for table `donors`
--

CREATE TABLE `donors` (
  `donor_id` int(10) NOT NULL,
  `name` varchar(200) NOT NULL,
  `city` varchar(70) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `fooddonationsgiven`
--

CREATE TABLE `fooddonationsgiven` (
  `DONER_NAME` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `CATEGORY` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `ITEM_NAME` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `ITEM_SIZE` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `DESCRIPTION` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `QUANITITY` int(11) NOT NULL,
  `INDIVIDUAL_COST` double NOT NULL,
  `TOATAL_COST` double NOT NULL,
  `ID` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

--
-- Table structure for table `fooddonationsreceved`
--

CREATE TABLE `fooddonationsreceved` (
  `ID` int(11) NOT NULL,
  `RECEVER_NAME` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `CATEGORY` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `ITEM_NAME` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `ITEM_SIZE` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `DESCRIPTION` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `QUANTITY` int(11) NOT NULL,
  `INDIVIDUAL_COST` double NOT NULL,
  `TOTAL_COST` double NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

--
-- Table structure for table `mock_inventory`
--

CREATE TABLE `mock_inventory` (
  `id` int(11) NOT NULL,
  `Donor Name` varchar(64) COLLATE utf8_unicode_ci NOT NULL,
  `Category` varchar(64) COLLATE utf8_unicode_ci NOT NULL,
  `Quantity` int(11) NOT NULL,
  `Type` varchar(64) COLLATE utf8_unicode_ci NOT NULL,
  `Units` varchar(32) COLLATE utf8_unicode_ci NOT NULL,
  `Value Each` int(11) NOT NULL,
  `Total Value` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

--
-- Dumping data for table `mock_inventory`
--

INSERT INTO `mock_inventory` (`id`, `Donor Name`, `Category`, `Quantity`, `Type`, `Units`, `Value Each`, `Total Value`) VALUES
(1, 'dolive', 'Assort Food', 7754, 'Dry', 'lb', 1, 7754),
(2, 'dynocero', 'Assort Food', 6679, 'Wet', 'lb', 1, 6679),
(3, 'skilith', 'Premium food', 3647, 'Dry', 'lb', 3, 10941),
(4, 'Petco', 'Assort Food', 8845, 'Wet', 'lb', 1, 8845),
(5, 'nonive', 'Assort Food', 7088, 'Dry', 'lb', 3, 21264),
(6, 'subile', 'Premium food', 9002, 'Dry', 'lb', 1, 9002),
(7, 'oyomia', 'Assort Food', 5030, 'Wet', 'lb', 1, 5030),
(8, 'yavee', 'Assort Food', 957, 'Dry', 'lb', 2, 1914),
(9, 'laudoid', 'Assort Food', 4067, 'Dry', 'lb', 1, 4067),
(10, 'MCACC', 'Premium food', 9417, 'Wet', 'lb', 1, 9417),
(11, 'euroxo', 'Assort Food', 1735, 'Wet', 'lb', 1, 1735),
(12, 'Krogers', 'Assort Food', 4321, 'Dry', 'lb', 1, 4321);

-- --------------------------------------------------------

--
-- Table structure for table `mock_survey`
--

CREATE TABLE `mock_survey` (
  `id` int(11) NOT NULL,
  `timestamp` timestamp NOT NULL DEFAULT current_timestamp(),
  `email` varchar(320) COLLATE utf8_unicode_ci NOT NULL,
  `wellness` int(11) NOT NULL,
  `hopefulness` int(11) NOT NULL,
  `sleep_per_day` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

--
-- Dumping data for table `mock_survey`
--

INSERT INTO `mock_survey` (`id`, `timestamp`, `email`, `wellness`, `hopefulness`, `sleep_per_day`) VALUES
(1, '2016-01-11 00:00:00', 'ameegan0@yellowbook.com', 3, 1, 8),
(2, '2016-02-01 00:00:00', 'ymccuffie1@fema.gov', 4, 5, 8),
(3, '2016-03-04 00:00:00', 'milyinykh2@netvibes.com', 6, 5, 7),
(4, '2016-05-07 00:00:00', 'rkleisel3@admin.ch', 4, 5, 14),
(5, '2016-06-17 00:00:00', 'oschall4@wiley.com', 7, 2, 11),
(6, '2016-07-18 00:00:00', 'ndrury5@utexas.edu', 1, 6, 9),
(7, '2016-09-18 00:00:00', 'ameegan0@yellowbook.com', 4, 3, 10),
(8, '2016-11-18 00:00:00', 'fhaslewood7@altervista.org', 3, 6, 14),
(9, '2017-01-18 00:00:00', 'neagell8@sciencedaily.com', 1, 4, 10),
(10, '2017-02-11 00:00:00', 'ameegan0@yellowbook.com', 5, 5, 14),
(11, '2017-04-11 00:00:00', 'rtathera@mashable.com', 2, 2, 16),
(12, '2017-06-11 00:00:00', 'jgurgeb@about.com', 1, 4, 13),
(13, '2017-08-11 00:00:00', 'ameegan0@yellowbook.com', 7, 5, 1),
(14, '2017-09-21 00:00:00', 'sblosed@economist.com', 6, 5, 9);

-- --------------------------------------------------------

--
-- Table structure for table `questions`
--

CREATE TABLE `questions` (
  `question_id` int(11) NOT NULL,
  `survey_id` int(10) NOT NULL,
  `question` text NOT NULL,
  `type` int(3) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `questions`
--

INSERT INTO `questions` (`question_id`, `survey_id`, `question`, `type`) VALUES
(1, 1, 'how well did you sleep?(on a scale of 1-7', 2),
(2, 2, 'how satisfied are you with the service(on a scale of 1-7)', 2),
(3, 1, 'what city are you in?', 1),
(4, 1, 'do you have a pet?', 3),
(5, 1, 'are we alive?', 3),
(6, 2, 'on a scale of 1-10 how much do you want to go to sleep?', 2),
(7, 1, 'can I leave now', 3);

-- --------------------------------------------------------

--
-- Table structure for table `response`
--

CREATE TABLE `response` (
  `response_id` int(11) NOT NULL,
  `user_email` varchar(200) NOT NULL,
  `question_id` int(11) NOT NULL,
  `response_text` varchar(200) NOT NULL,
  `response_int` int(10) NOT NULL,
  `response_bool` tinyint(1) NOT NULL,
  `time` date NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `response`
--

INSERT INTO `response` (`response_id`, `user_email`, `question_id`, `response_text`, `response_int`, `response_bool`, `time`) VALUES
(1, 'Aliquam.erat@pellentesquemassalobortis.com', 1, '', 3, 0, '2018-10-10'),
(2, 'tincidunt.dui.augue@necmollis.net', 1, '', 1, 0, '2018-10-10'),
(3, 'lobortis@loremluctus.net', 1, '', 3, 0, '2018-10-10'),
(4, 'tempus.risus@dignissimmagnaa.com', 1, '', 7, 0, '2018-10-10'),
(5, 'elit.Etiam.laoreet@sodalesat.co.uk', 1, '', 7, 0, '2018-10-10'),
(6, 'ac@sitametlorem.co.uk', 1, '', 2, 0, '2018-10-10'),
(7, 'eleifend.nec.malesuada@vitaealiquameros.edu', 1, '', 6, 0, '2018-10-10'),
(8, 'nisi.Mauris.nulla@cursuseteros.org', 1, '', 1, 0, '2018-10-10'),
(9, 'mus.Proin@risusat.edu', 1, '', 2, 0, '2018-10-10'),
(10, 'imperdiet.ullamcorper@congueturpis.ca', 1, '', 4, 0, '2018-10-10'),
(11, 'Donec.nibh.enim@uterosnon.edu', 1, '', 2, 0, '2018-10-10'),
(12, 'Aliquam.tincidunt@estmauris.ca', 1, '', 2, 0, '2018-10-10'),
(13, 'ullamcorper.nisl@loremeu.edu', 1, '', 6, 0, '2018-10-10'),
(14, 'amet.metus@Donecest.edu', 1, '', 4, 0, '2018-10-10'),
(15, 'Ut.semper.pretium@hendrerit.edu', 1, '', 6, 0, '2018-10-10'),
(16, 'at.velit.Cras@et.co.uk', 1, '', 1, 0, '2018-10-10'),
(17, 'arcu.vel@facilisisSuspendissecommodo.ca', 1, '', 6, 0, '2018-10-10'),
(18, 'libero.Integer@odioAliquam.net', 1, '', 2, 0, '2018-10-10'),
(19, 'Sed@acorci.org', 1, '', 1, 0, '2018-10-10'),
(20, 'Donec.consectetuer.mauris@semperetlacinia.net', 1, '', 4, 0, '2018-10-10'),
(21, 'at@orci.edu', 1, '', 7, 0, '2018-10-10'),
(22, 'justo.Proin@mattis.com', 1, '', 7, 0, '2018-10-10'),
(23, 'adipiscing@Nam.co.uk', 1, '', 1, 0, '2018-10-10'),
(24, 'quam.Curabitur.vel@velmaurisInteger.ca', 1, '', 6, 0, '2018-10-10'),
(25, 'neque@urna.edu', 1, '', 2, 0, '2018-10-10'),
(26, 'porttitor.scelerisque.neque@eudolor.ca', 1, '', 2, 0, '2018-10-10'),
(27, 'purus.ac@cursuseteros.org', 1, '', 1, 0, '2018-10-10'),
(28, 'semper@senectusetnetus.org', 1, '', 6, 0, '2018-10-10'),
(29, 'auctor.odio@lectus.org', 1, '', 4, 0, '2018-10-10'),
(30, 'nonummy@utpellentesqueeget.edu', 1, '', 3, 0, '2018-10-10'),
(31, 'Nullam@elementum.co.uk', 1, '', 6, 0, '2018-10-10'),
(32, 'imperdiet.ullamcorper@atnisiCum.net', 1, '', 1, 0, '2018-10-10'),
(33, 'iaculis.enim.sit@elitdictumeu.edu', 1, '', 4, 0, '2018-10-10'),
(34, 'aptent.taciti.sociosqu@nequeNullamnisl.org', 1, '', 6, 0, '2018-10-10'),
(35, 'Cum.sociis@nisisemsemper.ca', 1, '', 6, 0, '2018-10-10'),
(36, 'odio.auctor@varius.ca', 1, '', 2, 0, '2018-10-10'),
(37, 'Nullam.lobortis.quam@utdolordapibus.net', 1, '', 1, 0, '2018-10-10'),
(38, 'est.tempor@Donec.org', 1, '', 3, 0, '2018-10-10'),
(39, 'volutpat@ataugueid.ca', 1, '', 6, 0, '2018-10-10'),
(40, 'ultrices.sit@feliseget.ca', 1, '', 5, 0, '2018-10-10'),
(41, 'nulla@auguescelerisque.org', 1, '', 1, 0, '2018-10-10'),
(42, 'luctus.Curabitur@sem.ca', 1, '', 2, 0, '2018-10-10'),
(43, 'sollicitudin@ornareegestasligula.org', 1, '', 3, 0, '2018-10-10'),
(44, 'risus.Nulla.eget@ametconsectetuer.net', 1, '', 6, 0, '2018-10-10'),
(45, 'In@nec.edu', 1, '', 3, 0, '2018-10-10'),
(46, 'faucibus.orci.luctus@cubiliaCuraePhasellus.co.uk', 1, '', 7, 0, '2018-10-10'),
(47, 'lorem.semper@porttitortellus.co.uk', 1, '', 6, 0, '2018-10-10'),
(48, 'Vestibulum@Crasegetnisi.net', 1, '', 3, 0, '2018-10-10'),
(49, 'id.libero.Donec@odio.com', 1, '', 1, 0, '2018-10-10'),
(50, 'malesuada@dui.com', 1, '', 6, 0, '2018-10-10'),
(51, 'elit.Etiam@sedfacilisisvitae.co.uk', 1, '', 4, 0, '2018-10-10'),
(52, 'libero.Donec.consectetuer@ornare.com', 1, '', 3, 0, '2018-10-10'),
(53, 'condimentum.eget.volutpat@velitegestas.ca', 1, '', 5, 0, '2018-10-10'),
(54, 'dui.semper.et@duinec.com', 1, '', 7, 0, '2018-10-10'),
(55, 'facilisi@nonmagnaNam.com', 1, '', 3, 0, '2018-10-10'),
(56, 'eros@sem.net', 1, '', 7, 0, '2018-10-10'),
(57, 'dolor.dapibus.gravida@nuncestmollis.net', 1, '', 4, 0, '2018-10-10'),
(58, 'luctus.felis.purus@Nunc.com', 1, '', 4, 0, '2018-10-10'),
(59, 'ante@ante.net', 1, '', 1, 0, '2018-10-10'),
(60, 'tellus.sem@vestibulumMauris.com', 1, '', 2, 0, '2018-10-10'),
(61, 'imperdiet@Proinnonmassa.co.uk', 1, '', 6, 0, '2018-10-10'),
(62, 'ipsum.Phasellus.vitae@dolorQuisque.edu', 1, '', 5, 0, '2018-10-10'),
(63, 'ligula.consectetuer.rhoncus@dictummiac.com', 1, '', 6, 0, '2018-10-10'),
(64, 'tempor.est.ac@anteiaculis.edu', 1, '', 3, 0, '2018-10-10'),
(65, 'rhoncus@malesuadavel.com', 1, '', 5, 0, '2018-10-10'),
(66, 'fermentum.arcu@accumsan.ca', 1, '', 6, 0, '2018-10-10'),
(67, 'neque.Nullam.ut@Donec.co.uk', 1, '', 1, 0, '2018-10-10'),
(68, 'dapibus.rutrum@nonummyipsum.co.uk', 1, '', 3, 0, '2018-10-10'),
(69, 'sit.amet@inceptoshymenaeos.edu', 1, '', 3, 0, '2018-10-10'),
(70, 'vestibulum@nisi.net', 1, '', 7, 0, '2018-10-10'),
(71, 'enim.Mauris@vitae.ca', 1, '', 2, 0, '2018-10-10'),
(72, 'nec.cursus@litoratorquent.ca', 1, '', 1, 0, '2018-10-10'),
(73, 'felis@Class.org', 1, '', 3, 0, '2018-10-10'),
(74, 'faucibus.orci@placeratCrasdictum.org', 1, '', 4, 0, '2018-10-10'),
(75, 'sed@Maecenaslibero.org', 1, '', 2, 0, '2018-10-10'),
(76, 'neque@nequeMorbiquis.co.uk', 1, '', 6, 0, '2018-10-10'),
(77, 'mauris.Integer@auctor.com', 1, '', 6, 0, '2018-10-10'),
(78, 'et.ipsum.cursus@vitae.co.uk', 1, '', 2, 0, '2018-10-10'),
(79, 'dui.Cum.sociis@ipsum.edu', 1, '', 1, 0, '2018-10-10'),
(80, 'eget@laoreet.net', 1, '', 7, 0, '2018-10-10'),
(81, 'nec.mauris@vestibulum.net', 1, '', 1, 0, '2018-10-10'),
(82, 'Phasellus.vitae.mauris@metusfacilisislorem.org', 1, '', 4, 0, '2018-10-10'),
(83, 'libero.Morbi.accumsan@luctusvulputate.edu', 1, '', 2, 0, '2018-10-10'),
(84, 'tincidunt.nibh@pharetraNamac.co.uk', 1, '', 3, 0, '2018-10-10'),
(85, 'feugiat.Sed.nec@felis.ca', 1, '', 1, 0, '2018-10-10'),
(86, 'accumsan.interdum.libero@mi.co.uk', 1, '', 5, 0, '2018-10-10'),
(87, 'at@quisaccumsanconvallis.com', 1, '', 1, 0, '2018-10-10'),
(88, 'Nunc.pulvinar@mollislectus.org', 1, '', 2, 0, '2018-10-10'),
(89, 'non.hendrerit.id@gravida.net', 1, '', 2, 0, '2018-10-10'),
(90, 'varius.orci.in@ultricesa.com', 1, '', 2, 0, '2018-10-10'),
(91, 'semper.dui@anteNuncmauris.net', 1, '', 1, 0, '2018-10-10'),
(92, 'nunc@nullaanteiaculis.org', 1, '', 3, 0, '2018-10-10'),
(93, 'tempor.bibendum@quismassaMauris.net', 1, '', 3, 0, '2018-10-10'),
(94, 'Fusce.aliquam@tempusmauriserat.net', 1, '', 3, 0, '2018-10-10'),
(95, 'Donec.tincidunt@aliquet.com', 1, '', 4, 0, '2018-10-10'),
(96, 'odio.semper@Nuncacsem.ca', 1, '', 4, 0, '2018-10-10'),
(97, 'lorem@enimconsequat.net', 1, '', 4, 0, '2018-10-10'),
(98, 'adipiscing.ligula.Aenean@eget.net', 1, '', 3, 0, '2018-10-10'),
(99, 'convallis@nequeNullam.ca', 1, '', 7, 0, '2018-10-10'),
(100, 'ridiculus@quisdiamPellentesque.net', 1, '', 3, 0, '2018-10-10'),
(101, 'Aliquam.erat@pellentesquemassalobortis.com', 1, '', 6, 0, '2018-03-13'),
(102, 'tincidunt.dui.augue@necmollis.net', 1, '', 5, 0, '2018-02-10'),
(103, 'lobortis@loremluctus.net', 1, '', 3, 0, '2018-04-28'),
(104, 'tempus.risus@dignissimmagnaa.com', 1, '', 7, 0, '2018-07-28'),
(105, 'elit.Etiam.laoreet@sodalesat.co.uk', 1, '', 3, 0, '2018-08-09'),
(106, 'ac@sitametlorem.co.uk', 1, '', 1, 0, '2019-06-28'),
(107, 'eleifend.nec.malesuada@vitaealiquameros.edu', 1, '', 5, 0, '2018-01-26'),
(108, 'nisi.Mauris.nulla@cursuseteros.org', 1, '', 1, 0, '2019-08-19'),
(109, 'mus.Proin@risusat.edu', 1, '', 4, 0, '2018-05-08'),
(110, 'imperdiet.ullamcorper@congueturpis.ca', 1, '', 7, 0, '2019-09-03'),
(111, 'Donec.nibh.enim@uterosnon.edu', 1, '', 4, 0, '2018-11-23'),
(112, 'Aliquam.tincidunt@estmauris.ca', 1, '', 2, 0, '2018-11-05'),
(113, 'ullamcorper.nisl@loremeu.edu', 1, '', 5, 0, '2019-04-12'),
(114, 'amet.metus@Donecest.edu', 1, '', 3, 0, '2018-05-29'),
(115, 'Ut.semper.pretium@hendrerit.edu', 1, '', 6, 0, '2017-11-08'),
(116, 'at.velit.Cras@et.co.uk', 1, '', 4, 0, '2019-06-02'),
(117, 'arcu.vel@facilisisSuspendissecommodo.ca', 1, '', 6, 0, '2019-04-10'),
(118, 'libero.Integer@odioAliquam.net', 1, '', 5, 0, '2019-03-23'),
(119, 'Sed@acorci.org', 1, '', 6, 0, '2018-01-29'),
(120, 'Donec.consectetuer.mauris@semperetlacinia.net', 1, '', 7, 0, '2018-02-21'),
(121, 'at@orci.edu', 1, '', 3, 0, '2019-07-24'),
(122, 'justo.Proin@mattis.com', 1, '', 6, 0, '2019-08-08'),
(123, 'adipiscing@Nam.co.uk', 1, '', 1, 0, '2019-02-27'),
(124, 'quam.Curabitur.vel@velmaurisInteger.ca', 1, '', 2, 0, '2018-03-03'),
(125, 'neque@urna.edu', 1, '', 4, 0, '2019-08-14'),
(126, 'porttitor.scelerisque.neque@eudolor.ca', 1, '', 1, 0, '2018-09-30'),
(127, 'purus.ac@cursuseteros.org', 1, '', 6, 0, '2019-03-09'),
(128, 'semper@senectusetnetus.org', 1, '', 1, 0, '2017-11-23'),
(129, 'auctor.odio@lectus.org', 1, '', 1, 0, '2018-07-10'),
(130, 'nonummy@utpellentesqueeget.edu', 1, '', 5, 0, '2018-11-25'),
(131, 'Nullam@elementum.co.uk', 1, '', 6, 0, '2018-04-29'),
(132, 'imperdiet.ullamcorper@atnisiCum.net', 1, '', 4, 0, '2019-01-25'),
(133, 'iaculis.enim.sit@elitdictumeu.edu', 1, '', 4, 0, '2019-09-02'),
(134, 'aptent.taciti.sociosqu@nequeNullamnisl.org', 1, '', 5, 0, '2019-06-03'),
(135, 'Cum.sociis@nisisemsemper.ca', 1, '', 3, 0, '2019-02-15'),
(136, 'odio.auctor@varius.ca', 1, '', 5, 0, '2019-08-05'),
(137, 'Nullam.lobortis.quam@utdolordapibus.net', 1, '', 6, 0, '2019-09-07'),
(138, 'est.tempor@Donec.org', 1, '', 4, 0, '2019-04-21'),
(139, 'volutpat@ataugueid.ca', 1, '', 1, 0, '2018-01-28'),
(140, 'ultrices.sit@feliseget.ca', 1, '', 3, 0, '2018-08-24'),
(141, 'nulla@auguescelerisque.org', 1, '', 7, 0, '2019-07-07'),
(142, 'luctus.Curabitur@sem.ca', 1, '', 4, 0, '2017-11-10'),
(143, 'sollicitudin@ornareegestasligula.org', 1, '', 4, 0, '2018-06-22'),
(144, 'risus.Nulla.eget@ametconsectetuer.net', 1, '', 2, 0, '2017-10-23'),
(145, 'In@nec.edu', 1, '', 1, 0, '2019-04-04'),
(146, 'faucibus.orci.luctus@cubiliaCuraePhasellus.co.uk', 1, '', 2, 0, '2018-03-21'),
(147, 'lorem.semper@porttitortellus.co.uk', 1, '', 3, 0, '2017-11-29'),
(148, 'Vestibulum@Crasegetnisi.net', 1, '', 7, 0, '2018-09-28'),
(149, 'id.libero.Donec@odio.com', 1, '', 1, 0, '2018-12-10'),
(150, 'malesuada@dui.com', 1, '', 1, 0, '2018-12-20'),
(151, 'elit.Etiam@sedfacilisisvitae.co.uk', 1, '', 2, 0, '2017-12-05'),
(152, 'libero.Donec.consectetuer@ornare.com', 1, '', 1, 0, '2018-01-24'),
(153, 'condimentum.eget.volutpat@velitegestas.ca', 1, '', 6, 0, '2019-01-24'),
(154, 'dui.semper.et@duinec.com', 1, '', 2, 0, '2019-04-01'),
(155, 'facilisi@nonmagnaNam.com', 1, '', 6, 0, '2017-11-09'),
(156, 'eros@sem.net', 1, '', 3, 0, '2017-10-21'),
(157, 'dolor.dapibus.gravida@nuncestmollis.net', 1, '', 5, 0, '2018-02-14'),
(158, 'luctus.felis.purus@Nunc.com', 1, '', 1, 0, '2019-03-15'),
(159, 'ante@ante.net', 1, '', 6, 0, '2018-09-06'),
(160, 'tellus.sem@vestibulumMauris.com', 1, '', 6, 0, '2017-11-11'),
(161, 'imperdiet@Proinnonmassa.co.uk', 1, '', 4, 0, '2018-03-03'),
(162, 'ipsum.Phasellus.vitae@dolorQuisque.edu', 1, '', 6, 0, '2019-05-25'),
(163, 'ligula.consectetuer.rhoncus@dictummiac.com', 1, '', 1, 0, '2018-02-03'),
(164, 'tempor.est.ac@anteiaculis.edu', 1, '', 6, 0, '2019-01-02'),
(165, 'rhoncus@malesuadavel.com', 1, '', 6, 0, '2019-06-26'),
(166, 'fermentum.arcu@accumsan.ca', 1, '', 6, 0, '2019-09-22'),
(167, 'neque.Nullam.ut@Donec.co.uk', 1, '', 4, 0, '2018-08-28'),
(168, 'dapibus.rutrum@nonummyipsum.co.uk', 1, '', 7, 0, '2018-02-16'),
(169, 'sit.amet@inceptoshymenaeos.edu', 1, '', 6, 0, '2019-06-22'),
(170, 'vestibulum@nisi.net', 1, '', 1, 0, '2018-04-13'),
(171, 'enim.Mauris@vitae.ca', 1, '', 2, 0, '2018-01-21'),
(172, 'nec.cursus@litoratorquent.ca', 1, '', 1, 0, '2019-09-26'),
(173, 'felis@Class.org', 1, '', 3, 0, '2018-10-19'),
(174, 'faucibus.orci@placeratCrasdictum.org', 1, '', 1, 0, '2019-04-17'),
(175, 'sed@Maecenaslibero.org', 1, '', 7, 0, '2018-03-15'),
(176, 'neque@nequeMorbiquis.co.uk', 1, '', 6, 0, '2019-04-09'),
(177, 'mauris.Integer@auctor.com', 1, '', 2, 0, '2019-02-06'),
(178, 'et.ipsum.cursus@vitae.co.uk', 1, '', 5, 0, '2018-10-12'),
(179, 'dui.Cum.sociis@ipsum.edu', 1, '', 1, 0, '2018-07-23'),
(180, 'eget@laoreet.net', 1, '', 5, 0, '2018-12-26'),
(181, 'nec.mauris@vestibulum.net', 1, '', 2, 0, '2017-11-09'),
(182, 'Phasellus.vitae.mauris@metusfacilisislorem.org', 1, '', 5, 0, '2018-04-04'),
(183, 'libero.Morbi.accumsan@luctusvulputate.edu', 1, '', 4, 0, '2019-03-19'),
(184, 'tincidunt.nibh@pharetraNamac.co.uk', 1, '', 7, 0, '2018-01-20'),
(185, 'feugiat.Sed.nec@felis.ca', 1, '', 7, 0, '2019-09-08'),
(186, 'accumsan.interdum.libero@mi.co.uk', 1, '', 2, 0, '2017-11-11'),
(187, 'at@quisaccumsanconvallis.com', 1, '', 4, 0, '2017-12-06'),
(188, 'Nunc.pulvinar@mollislectus.org', 1, '', 6, 0, '2018-11-08'),
(189, 'non.hendrerit.id@gravida.net', 1, '', 5, 0, '2019-09-30'),
(190, 'varius.orci.in@ultricesa.com', 1, '', 5, 0, '2018-09-21'),
(191, 'semper.dui@anteNuncmauris.net', 1, '', 1, 0, '2019-10-18'),
(192, 'nunc@nullaanteiaculis.org', 1, '', 4, 0, '2018-01-22'),
(193, 'tempor.bibendum@quismassaMauris.net', 1, '', 3, 0, '2018-01-29'),
(194, 'Fusce.aliquam@tempusmauriserat.net', 1, '', 7, 0, '2018-06-13'),
(195, 'Donec.tincidunt@aliquet.com', 1, '', 6, 0, '2019-03-15'),
(196, 'odio.semper@Nuncacsem.ca', 1, '', 5, 0, '2019-08-19'),
(197, 'lorem@enimconsequat.net', 1, '', 7, 0, '2018-01-10'),
(198, 'adipiscing.ligula.Aenean@eget.net', 1, '', 5, 0, '2019-09-02'),
(199, 'convallis@nequeNullam.ca', 1, '', 7, 0, '2018-08-31'),
(200, 'ridiculus@quisdiamPellentesque.net', 1, '', 1, 0, '2018-01-31'),
(201, 'lol@gmail.com', 1, '', 7, 0, '0000-00-00'),
(202, 'lol@gmail.com', 4, '', 0, 1, '0000-00-00'),
(203, 'lol@gmail.com', 1, '', 7, 0, '0000-00-00'),
(204, 'lol@gmail.com', 3, 'Phoenix', 0, 0, '0000-00-00'),
(205, 'lol@gmail.com', 4, '', 0, 1, '0000-00-00'),
(206, 'lol@gmail.com', 1, '', 2, 0, '0000-00-00'),
(207, 'lol@gmail.com', 3, 'Phoenix', 0, 0, '0000-00-00'),
(208, 'lol@gmail.com', 4, '', 0, 0, '0000-00-00'),
(209, 'lol@gmail.com', 1, '', 2, 0, '0000-00-00'),
(210, 'lol@gmail.com', 3, 'Phoenix', 0, 0, '0000-00-00'),
(211, 'lol@gmail.com', 4, '', 0, 0, '0000-00-00'),
(212, 'lol@gmail.com', 1, '', 2, 0, '2018-10-21'),
(213, 'lol@gmail.com', 3, 'Phoenix', 0, 0, '2018-10-21'),
(214, 'lol@gmail.com', 4, '', 0, 0, '2018-10-21');

-- --------------------------------------------------------

--
-- Table structure for table `USER`
--

CREATE TABLE `USER` (
  `EMAIL` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `PASSWORD` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `ADMINCHK` tinyint(2) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

--
-- Table structure for table `users`
--

CREATE TABLE `users` (
  `user_id` int(10) NOT NULL,
  `name` varchar(100) NOT NULL,
  `city` varchar(70) NOT NULL,
  `email` varchar(100) NOT NULL,
  `password` varchar(50) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Indexes for dumped tables
--

--
-- Indexes for table `assetsgiven`
--
ALTER TABLE `assetsgiven`
  ADD PRIMARY KEY (`ID`);

--
-- Indexes for table `disastervets`
--
ALTER TABLE `disastervets`
  ADD PRIMARY KEY (`ID`);

--
-- Indexes for table `donors`
--
ALTER TABLE `donors`
  ADD PRIMARY KEY (`donor_id`);

--
-- Indexes for table `fooddonationsgiven`
--
ALTER TABLE `fooddonationsgiven`
  ADD PRIMARY KEY (`ID`);

--
-- Indexes for table `fooddonationsreceved`
--
ALTER TABLE `fooddonationsreceved`
  ADD PRIMARY KEY (`ID`);

--
-- Indexes for table `mock_inventory`
--
ALTER TABLE `mock_inventory`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `mock_survey`
--
ALTER TABLE `mock_survey`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `questions`
--
ALTER TABLE `questions`
  ADD PRIMARY KEY (`question_id`);

--
-- Indexes for table `response`
--
ALTER TABLE `response`
  ADD PRIMARY KEY (`response_id`);

--
-- Indexes for table `USER`
--
ALTER TABLE `USER`
  ADD PRIMARY KEY (`EMAIL`);

--
-- Indexes for table `users`
--
ALTER TABLE `users`
  ADD PRIMARY KEY (`user_id`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `assetsgiven`
--
ALTER TABLE `assetsgiven`
  MODIFY `ID` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT for table `disastervets`
--
ALTER TABLE `disastervets`
  MODIFY `ID` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT for table `donors`
--
ALTER TABLE `donors`
  MODIFY `donor_id` int(10) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT for table `fooddonationsgiven`
--
ALTER TABLE `fooddonationsgiven`
  MODIFY `ID` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT for table `fooddonationsreceved`
--
ALTER TABLE `fooddonationsreceved`
  MODIFY `ID` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT for table `mock_inventory`
--
ALTER TABLE `mock_inventory`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=13;

--
-- AUTO_INCREMENT for table `mock_survey`
--
ALTER TABLE `mock_survey`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=15;

--
-- AUTO_INCREMENT for table `questions`
--
ALTER TABLE `questions`
  MODIFY `question_id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=8;

--
-- AUTO_INCREMENT for table `response`
--
ALTER TABLE `response`
  MODIFY `response_id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=215;

--
-- AUTO_INCREMENT for table `users`
--
ALTER TABLE `users`
  MODIFY `user_id` int(10) NOT NULL AUTO_INCREMENT;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

