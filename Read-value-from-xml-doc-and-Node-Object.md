Sometime we need get result from xml file. There are more than one method to parse the xml. Dom/SAX/JAXB etc.Following example is use Xpath method to read node value from doc and Node Object.
XML struct:
<?xml version="1.0" encoding="UTF-8"?>
<root>
<pub>
<requestTime>请求时间（YYYY-MM-DD HH24:MI:SS）</requestTime>
<responseTime>响应时间（YYYY-MM-DD HH24:MI:SS）</responseTime>
<counts>响应记录条数</counts>
<status>状态（0成功 1失败）</status>
<message>成功失败原因</message>
</pub>
<orders>
<order>
<orderNo>订单编号</orderNo>
			<waybillNo>运单编号</waybillNo>
            <in>
		<status>业务单据状态</status>
		<statusTime>业务单据状态时间</statusTime>
		<distStatus>核放单据状态时间</distStatus>
		<distStatusTime>运单号</ distStatusTime>
            </in>
            <out>
		<status>业务单据状态</status>
		<statusTime>业务单据状态时间</statusTime>
		<distStatus>核放单据状态</distStatus>
		<distStatusTime>核放单状态时间</ distStatusTime>
	</out>
</order>
…
</orders>
</root>

Snippet:

 public java.util.List<OrderStatus> getOrderStatus(String xml){
        java.util.List<OrderStatus> orders = new ArrayList<OrderStatus>();
        DocumentBuilderFactory dFactory = DocumentBuilderFactory.newInstance();
        try {
            DocumentBuilder dBuilder = null;
            dBuilder = dFactory.newDocumentBuilder();
            Document doc = dBuilder.parse(new InputSource(new StringReader(xml)));
            XPathFactory xPathFactory = XPathFactory.newInstance();
            XPath xPath = xPathFactory.newXPath();
            XPathExpression orderExpress = xPath.compile("/root/orders/order");
            NodeList nodes = (NodeList) orderExpress.evaluate(doc.getDocumentElement(), XPathConstants.NODESET);
            OrderStatus orderStatus = null;
            for(int i = 0 ;i < nodes.getLength() ; i++){
                orderStatus = new OrderStatus();
                Node orderNode = nodes.item(i);
                orderStatus.setOrderNo(((Node) xPath.compile("orderNo").evaluate(orderNode,XPathConstants.NODE)).getTextContent().trim());
                orderStatus.setLogisticsNo(((Node) xPath.compile("waybillNo").evaluate(orderNode, XPathConstants.NODE)).getTextContent().trim());
                orderStatus.setOutStatus(((Node) xPath.compile("out/status").evaluate(orderNode,XPathConstants.NODE)).getTextContent().trim());
                orders.add(orderStatus);
            }
            int length = nodes.getLength();
        } catch (SAXException | ParserConfigurationException | XPathExpressionException e) {
            e.printStackTrace();
        }catch (IOException e) {
            e.printStackTrace();
        }

        return orders;
    }


