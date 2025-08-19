provider "aws" {
  region = "us-east-1"
}

################# terraform code to crate mult-teir ec2 servers ########################
resource "aws_instance" "servers" {
  ami           = "ami-0263dd5562cf9d185"
  instance_type = "t3.micro"
  tags = {
    Name = "hcl"
  }

}
